# gcd & lcm Commands

Calculate Greatest Common Divisor (GCD) and Least Common Multiple (LCM) using efficient algorithms. These fundamental operations are essential for fraction arithmetic, number theory, and cryptographic applications.

## 📝 GCD Command

### Syntax
```bash
modarithm gcd --numbers <number1,number2,...>
```

### Parameters
- `--numbers <numbers>` - Comma-separated list of integers
- `--json` - Output in JSON format
- `--help` - Show command help

### Examples

#### Basic GCD Calculation
```bash
modarithm gcd --numbers "48,18"
# Output: 6
```

#### Multiple Numbers
```bash
modarithm gcd --numbers "12,18,24"
# Output: 6
```

#### Negative Numbers
```bash
modarithm gcd --numbers "-15,25"
# Output: 5
```

#### JSON Output
```bash
modarithm gcd --numbers "84,30" --json
```
**Output:**
```json
{
  "numbers": [84, 30],
  "result": 6,
  "algorithm": "euclidean"
}
```

---

## 📝 LCM Command

### Syntax
```bash
modarithm lcm --numbers <number1,number2,...>
```

### Parameters
- `--numbers <numbers>` - Comma-separated list of integers
- `--json` - Output in JSON format
- `--help` - Show command help

### Examples

#### Basic LCM Calculation
```bash
modarithm lcm --numbers "12,18"
# Output: 36
```

#### Multiple Numbers
```bash
modarithm lcm --numbers "4,6,8"
# Output: 24
```

#### Coprime Numbers
```bash
modarithm lcm --numbers "7,13"
# Output: 91 (since gcd(7,13) = 1, lcm = 7×13)
```

#### JSON Output
```bash
modarithm lcm --numbers "15,25" --json
```
**Output:**
```json
{
  "numbers": [15, 25],
  "result": 75,
  "gcd": 5,
  "formula": "LCM(a,b) = |a*b| / GCD(a,b)"
}
```

---

## 🧮 Mathematical Background

### Greatest Common Divisor (GCD)

**Definition:** The largest positive integer that divides all given numbers.

**Mathematical notation:** `gcd(a, b) = max{d ∈ ℤ⁺ : d | a ∧ d | b}`

#### Algorithm: Euclidean Algorithm
Based on the property: `gcd(a, b) = gcd(b, a mod b)` when `b ≠ 0`

**Example trace for gcd(84, 30):**
| Step | a  | b  | a mod b | Operation |
|------|----|----|---------|-----------|
| 1    | 84 | 30 | 24      | 84 = 30×2 + 24 |
| 2    | 30 | 24 | 6       | 30 = 24×1 + 6  |
| 3    | 24 | 6  | 0       | 24 = 6×4 + 0   |
| 4    | 6  | 0  | -       | **GCD = 6**    |

### Least Common Multiple (LCM)

**Definition:** The smallest positive integer that is divisible by all given numbers.

**Mathematical notation:** `lcm(a, b) = min{m ∈ ℤ⁺ : a | m ∧ b | m}`

#### Formula: Using GCD Relationship
`LCM(a, b) = |a × b| / GCD(a, b)` when a ≠ 0 and b ≠ 0

#### Fundamental Relationship
**GCD(a, b) × LCM(a, b) = |a × b|**

---

## 🎯 Use Cases

### 1. Fraction Operations

#### Simplifying Fractions
```bash
# Simplify 84/30
modarithm gcd --numbers "84,30"
# Output: 6
# Simplified fraction: (84÷6)/(30÷6) = 14/5
```

#### Finding Common Denominators
```bash
# Add fractions 1/12 + 1/18
modarithm lcm --numbers "12,18"
# Output: 36
# Convert: 1/12 = 3/36, 1/18 = 2/36
# Result: 3/36 + 2/36 = 5/36
```

### 2. Practical Problems

#### Gear Alignment
```bash
# Two gears with 15 and 25 teeth
modarithm lcm --numbers "15,25"
# Output: 75
# They align every 75 teeth movements
# Gear 1: 75÷15 = 5 rotations
# Gear 2: 75÷25 = 3 rotations
```

#### Scheduling Events
```bash
# Events every 15 and 25 minutes
modarithm lcm --numbers "15,25"
# Output: 75
# They coincide every 75 minutes (1h 15min)
```

### 3. Number Theory Applications

#### Checking Coprimality
```bash
# Two numbers are coprime if gcd = 1
modarithm gcd --numbers "17,19"
# Output: 1 (coprime)

modarithm gcd --numbers "6,9"
# Output: 3 (not coprime)
```

#### Verifying Mathematical Relationships
```bash
# Verify: gcd(a,b) × lcm(a,b) = a × b
modarithm gcd --numbers "12,18"  # Result: 6
modarithm lcm --numbers "12,18"  # Result: 36
# Check: 6 × 36 = 216 = 12 × 18 ✓
```

---

## 🔧 Advanced Examples

### Scripting Integration

#### Bash Script for Fraction Simplification
```bash
#!/bin/bash

simplify_fraction() {
    local numerator=$1
    local denominator=$2
    
    gcd=$(modarithm gcd --numbers "$numerator,$denominator")
    simplified_num=$((numerator / gcd))
    simplified_den=$((denominator / gcd))
    
    echo "$numerator/$denominator = $simplified_num/$simplified_den"
}

# Usage
simplify_fraction 84 30
# Output: 84/30 = 14/5
```

#### Python Integration
```python
import subprocess
import json

def get_gcd_lcm(a, b):
    gcd_result = subprocess.run([
        'modarithm', 'gcd', '--numbers', f'{a},{b}', '--json'
    ], capture_output=True, text=True)
    
    lcm_result = subprocess.run([
        'modarithm', 'lcm', '--numbers', f'{a},{b}', '--json'
    ], capture_output=True, text=True)
    
    gcd_data = json.loads(gcd_result.stdout)
    lcm_data = json.loads(lcm_result.stdout)
    
    return {
        'gcd': gcd_data['result'],
        'lcm': lcm_data['result'],
        'numbers': [a, b]
    }

# Usage
result = get_gcd_lcm(48, 18)
print(f"GCD: {result['gcd']}, LCM: {result['lcm']}")
# Output: GCD: 6, LCM: 144
```

### Multiple Number Calculations

#### Finding GCD of Multiple Numbers
```bash
# GCD of more than two numbers
modarithm gcd --numbers "60,48,36,24"
# Process: gcd(60,48) = 12, gcd(12,36) = 12, gcd(12,24) = 12
# Output: 12
```

#### LCM of Multiple Numbers
```bash
# LCM of multiple numbers
modarithm lcm --numbers "6,8,12"
# Process: lcm(6,8) = 24, lcm(24,12) = 24
# Output: 24
```

### Complex Problem Solving

#### Chinese Remainder Theorem Prerequisites
```bash
# Check if moduli are pairwise coprime
modarithm gcd --numbers "3,5"   # Should be 1
modarithm gcd --numbers "3,7"   # Should be 1
modarithm gcd --numbers "5,7"   # Should be 1

# If all GCDs are 1, find the combined modulus
modarithm lcm --numbers "3,5,7"
# Output: 105 (since they're pairwise coprime, LCM = product)
```

---

## ⚠️ Edge Cases and Considerations

### Special Input Values

#### Zero Inputs
```bash
modarithm gcd --numbers "0,15"
# Output: 15 (gcd(0,n) = |n|)

modarithm lcm --numbers "0,15"
# Output: 0 (lcm(0,n) = 0)
```

#### Negative Numbers
```bash
modarithm gcd --numbers "-12,18"
# Output: 6 (gcd works with absolute values)

modarithm lcm --numbers "-12,18"
# Output: 36 (result is always positive)
```

#### Large Numbers
```bash
# Efficient handling of large integers
modarithm gcd --numbers "123456789,987654321"
modarithm lcm --numbers "123456789,987654321"
```

### Performance Characteristics

- **GCD Time Complexity:** O(log min(a,b)) - very efficient
- **LCM Time Complexity:** O(log min(a,b)) + O(1) multiplication
- **Memory Usage:** Constant space for algorithm execution
- **Precision:** Limited by Go's integer type (typically 64-bit)

---

## 🧪 Mathematical Properties and Verification

### Properties of GCD

1. **Commutative:** `gcd(a,b) = gcd(b,a)`
2. **Associative:** `gcd(gcd(a,b),c) = gcd(a,gcd(b,c))`
3. **Identity:** `gcd(a,0) = |a|`
4. **Coprimality:** `gcd(a,b) = 1` iff a and b are coprime

### Properties of LCM

1. **Commutative:** `lcm(a,b) = lcm(b,a)`
2. **Associative:** `lcm(lcm(a,b),c) = lcm(a,lcm(b,c))`
3. **Identity:** `lcm(a,1) = |a|`
4. **Absorption:** `lcm(a,0) = 0`

### Verification Examples

#### Test Commutativity
```bash
modarithm gcd --numbers "15,25"  # Output: 5
modarithm gcd --numbers "25,15"  # Output: 5
```

#### Test Fundamental Relationship
```bash
# For any integers a, b: gcd(a,b) × lcm(a,b) = |a × b|
a=24; b=36
gcd=$(modarithm gcd --numbers "$a,$b")
lcm=$(modarithm lcm --numbers "$a,$b")
echo "gcd=$gcd, lcm=$lcm"
echo "gcd×lcm=$(($gcd * $lcm)), |a×b|=$(($a * $b))"
# Verify they're equal
```

---

## 🔗 Related Commands

- **[multiples](multiples)** - Generate multiples to visualize common multiples
- **[inverse](inverse)** - Modular inverse requires gcd(a,m) = 1
- **[congruence](congruence)** - Uses GCD for solving linear congruences

---

## 📖 Mathematical References

- **Elementary Number Theory** by David Burton - Euclidean Algorithm
- **A Friendly Introduction to Number Theory** by Joseph Silverman - GCD and LCM
- **Introduction to Number Theory** by Hardy & Wright - Classical algorithms

---

## 💡 Tips and Tricks

1. **Use JSON output** for scripting and automation
2. **Verify relationships** like gcd×lcm = |a×b| for validation
3. **Check coprimality** with gcd before using certain algorithms
4. **Combine with other commands** for complex number theory problems
5. **Handle edge cases** like zero and negative inputs appropriately

---

*Master the fundamentals of divisibility with GCD and LCM operations!* 🧮✨
