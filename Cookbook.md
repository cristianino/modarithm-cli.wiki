# Cookbook - Practical Recipes

This cookbook provides practical recipes and real-world examples for using Modarithm CLI to solve common mathematical problems.

## 🧮 Number Theory Recipes

### Recipe 1: Finding the Largest Two-Digit Multiple

**Problem:** What is the largest two-digit multiple of 6?

```bash
# Generate multiples of 6 and find the largest two-digit one
modarithm multiples --n 6 --limit 20 --group pos
# Output: [6 12 18 24 30 36 42 48 54 60 66 72 78 84 90 96]
# Answer: 96 (largest two-digit multiple of 6)
```

**Mathematical explanation:** We need multiples ≤ 99. Since 99 ÷ 6 = 16.5, the answer is 6 × 16 = 96.

### Recipe 2: Finding the Largest Three-Digit Multiple

**Problem:** What is the largest three-digit multiple of 7?

```bash
# Calculate: floor(999 ÷ 7) × 7
modarithm multiples --n 7 --limit 150 --group pos | tail -n 10
# Or calculate directly: 999 ÷ 7 = 142.71..., so 7 × 142 = 994
```

**Alternative approach using modular arithmetic:**
```bash
# Check remainder: 999 mod 7
# Then 999 - remainder gives the largest three-digit multiple
# 999 = 7 × 142 + 5, so answer is 999 - 5 = 994
```

### Recipe 3: Common Fraction Operations

**Problem:** Add fractions 1/12 + 1/18 by finding common denominator

```bash
# Step 1: Find LCM of denominators
modarithm lcm --numbers "12,18"
# Output: 36

# Step 2: Convert fractions
# 1/12 = 3/36, 1/18 = 2/36
# Result: 3/36 + 2/36 = 5/36

# Step 3: Simplify by finding GCD
modarithm gcd --numbers "5,36"
# Output: 1 (already in simplest form)
```

### Recipe 4: Gear and Wheel Problems

**Problem:** Two gears with 15 and 25 teeth. After how many rotations of the first gear do they return to the same position?

```bash
# Find LCM to determine when they align
modarithm lcm --numbers "15,25"
# Output: 75

# Analysis:
# - First gear (15 teeth): 75 ÷ 15 = 5 rotations
# - Second gear (25 teeth): 75 ÷ 25 = 3 rotations
# They align every 75 teeth movements
```

---

## 🔐 Cryptography Foundations

### Recipe 5: Modular Inverse for Cryptography

**Problem:** Find the decryption key for a simple cipher where encryption key is 3 and modulus is 26 (alphabet size).

```bash
# Find modular inverse of 3 mod 26
modarithm inverse --number 3 --modulus 26
# Output: 9

# Verification: 3 × 9 = 27 ≡ 1 (mod 26)
modarithm modexp --base 3 --exponent 1 --modulus 26
# Then multiply by 9 to verify
```

**Usage:** If encryption is `E(x) = 3x mod 26`, then decryption is `D(x) = 9x mod 26`.

### Recipe 6: Fast Exponentiation for Large Numbers

**Problem:** Calculate 5^117 mod 19 efficiently (useful in cryptographic protocols).

```bash
# Direct calculation using fast modular exponentiation
modarithm modexp --base 5 --exponent 117 --modulus 19
# Output: 1

# This demonstrates Fermat's Little Theorem: a^(p-1) ≡ 1 (mod p) for prime p
# Since 19 is prime and gcd(5,19) = 1, we have 5^18 ≡ 1 (mod 19)
# 117 = 18 × 6 + 9, so 5^117 ≡ 5^9 (mod 19)
```

### Recipe 7: Chinese Remainder Theorem Setup

**Problem:** Verify conditions for Chinese Remainder Theorem application.

```bash
# Check if moduli are pairwise coprime for CRT
modarithm gcd --numbers "3,5"    # Should be 1
modarithm gcd --numbers "3,7"    # Should be 1  
modarithm gcd --numbers "5,7"    # Should be 1

# If all GCDs are 1, then moduli 3, 5, 7 can be used in CRT
# The system will have a unique solution modulo 3×5×7 = 105
modarithm lcm --numbers "3,5,7"
# Output: 105 (since all are coprime, LCM equals their product)
```

---

## 📊 Data Analysis and Patterns

### Recipe 8: Finding Patterns in Sequences

**Problem:** Analyze the pattern of squares modulo a number.

```bash
# Check squares mod 8
for i in {0..7}; do
  result=$(modarithm modexp --base $i --exponent 2 --modulus 8)
  echo "$i² ≡ $result (mod 8)"
done

# This reveals that squares mod 8 can only be 0, 1, or 4
# Useful for understanding quadratic residues
```

### Recipe 9: Periodic Behavior in Modular Exponentiation

**Problem:** Find the order of an element (smallest positive power that gives 1).

```bash
# Find the order of 2 modulo 7
modarithm modexp --base 2 --exponent 1 --modulus 7  # 2
modarithm modexp --base 2 --exponent 2 --modulus 7  # 4
modarithm modexp --base 2 --exponent 3 --modulus 7  # 1

# The order of 2 modulo 7 is 3 (since 2³ ≡ 1 mod 7)
```

---

## 🎲 Probability and Statistics

### Recipe 10: Birthday Paradox Setup

**Problem:** Calculate probabilities for collision analysis.

```bash
# For birthday paradox with 365 days
# We need to understand when P(collision) > 0.5
# This involves calculations like 364/365 × 363/365 × ...

# Check if 365 and various group sizes are coprime
modarithm gcd --numbers "365,23"  # For 23 people
modarithm gcd --numbers "365,50"  # For 50 people

# These GCD calculations help in exact probability formulations
```

---

## 🔧 Engineering Applications

### Recipe 11: Signal Processing - Sampling Rates

**Problem:** Two signals sampled at 44.1 kHz and 48 kHz. Find their common period.

```bash
# Convert to integers: 44100 Hz and 48000 Hz
modarithm gcd --numbers "44100,48000"
# Output: 300

# The signals align every 300 Hz
# Common period = LCM(44100, 48000) / (44100 × 48000)
modarithm lcm --numbers "44100,48000"
# Output: 7056000

# They synchronize every 7056000 / (44100 × 48000) seconds
```

### Recipe 12: Scheduling Problems

**Problem:** Three processes run every 4, 6, and 9 time units. When do they all start together?

```bash
# Find LCM of all periods
modarithm lcm --numbers "4,6,9"
# Output: 36

# All three processes start together every 36 time units
# Individual frequencies: 36/4 = 9, 36/6 = 6, 36/9 = 4 times per cycle
```

---

## 🎯 Advanced Problem Solving

### Recipe 13: Diophantine Equation Solutions

**Problem:** Solve 12x + 18y = gcd(12,18) for integers x, y.

```bash
# First find GCD
modarithm gcd --numbers "12,18"
# Output: 6

# The equation 12x + 18y = 6 has integer solutions
# Simplify: 2x + 3y = 1
# One solution: x = 2, y = -1 (since 2×2 + 3×(-1) = 1)
# General solution: x = 2 + 3t, y = -1 - 2t for integer t
```

### Recipe 14: Modular System Verification

**Problem:** Verify a solution to a system of congruences.

```bash
# System: x ≡ 2 (mod 3), x ≡ 1 (mod 5), x ≡ 3 (mod 7)
# Proposed solution: x = 52

# Verify each congruence
modarithm congruence --a 52 --b 2 --mod 3  # Should be true
modarithm congruence --a 52 --b 1 --mod 5  # Should be true  
modarithm congruence --a 52 --b 3 --mod 7  # Should be true

# Check uniqueness modulo 3×5×7 = 105
modarithm lcm --numbers "3,5,7"
# Output: 105
```

---

## 💡 Tips and Tricks

### Efficiency Tips

1. **Use JSON output for scripting:**
   ```bash
   result=$(modarithm gcd --numbers "48,18" --json)
   echo $result | jq '.result'
   ```

2. **Combine commands for complex calculations:**
   ```bash
   # Find GCD, then calculate based on result
   gcd=$(modarithm gcd --numbers "84,30")
   echo "Simplified fraction: $((84/gcd))/$((30/gcd))"
   ```

3. **Batch processing with loops:**
   ```bash
   for n in 2 3 5 7 11; do
     echo "Multiples of $n:"
     modarithm multiples --n $n --limit 5 --group pos
   done
   ```

### Mathematical Insights

- **Always verify results** with mathematical properties
- **Use small examples** to understand patterns before scaling up
- **Check edge cases** like zero, negative numbers, and large values
- **Combine multiple commands** to solve complex problems step by step

---

## 🔗 Related Resources

- **[Commands Reference](Commands)** - Detailed documentation for each command
- **[JSON Output Guide](JSON-Output)** - Understanding structured output
- **[Mathematical Formulas](https://github.com/cristianino/modarithm-cli/blob/main/MATH_FORMULAS.md)** - Deep dive into algorithms

---

*Happy problem solving with modular arithmetic!* 🚀
