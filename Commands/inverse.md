# inverse Command

Calculate modular multiplicative inverse using the Extended Euclidean Algorithm. Essential for cryptographic operations, solving linear congruences, and modular division.

## 📝 Syntax

```bash
modarithm inverse --number <a> --modulus <m>
```

## 🎛️ Parameters

### Required Parameters
- `--number <a>` - The number to find the inverse of
- `--modulus <m>` - The modulus

### Optional Parameters
- `--json` - Output in JSON format
- `--help` - Show command help

---

## 🌟 Examples

### Basic Usage

#### When Inverse Exists
```bash
modarithm inverse --number 3 --modulus 7
# Output: 5
# Verification: (3 × 5) mod 7 = 15 mod 7 = 1
```

#### When Inverse Doesn't Exist
```bash
modarithm inverse --number 6 --modulus 9
# Output: No inverse exists (gcd(6, 9) ≠ 1)
```

### JSON Output Examples

#### Successful Inverse
```bash
modarithm inverse --number 7 --modulus 26 --json
```
**Output:**
```json
{
  "number": 7,
  "modulus": 26,
  "inverse": 15,
  "exists": true,
  "verification": "7 * 15 ≡ 1 (mod 26)",
  "gcd": 1
}
```

#### No Inverse Exists
```bash
modarithm inverse --number 4 --modulus 8 --json
```
**Output:**
```json
{
  "number": 4,
  "modulus": 8,
  "inverse": null,
  "exists": false,
  "reason": "gcd(4, 8) = 4 ≠ 1",
  "gcd": 4
}
```

---

## 🧮 Mathematical Background

### Definition
The modular multiplicative inverse of `a` modulo `m` is an integer `x` such that:
**`a × x ≡ 1 (mod m)`**

### Existence Condition
The inverse exists if and only if `gcd(a, m) = 1` (a and m are coprime).

### Algorithm: Extended Euclidean Algorithm
Finds integers x, y such that `ax + my = gcd(a, m)`
When `gcd(a, m) = 1`, we have `ax + my = 1`, so `ax ≡ 1 (mod m)`

#### Example: Finding inverse of 7 mod 26
```
26 = 7×3 + 5    →    5 = 26 - 7×3
7 = 5×1 + 2     →    2 = 7 - 5×1 = 7 - (26 - 7×3)×1 = 7×4 - 26×1
5 = 2×2 + 1     →    1 = 5 - 2×2 = (26 - 7×3) - (7×4 - 26×1)×2
                     1 = 26×3 - 7×11

Therefore: 7×(-11) ≡ 1 (mod 26)
Since -11 ≡ 15 (mod 26), the inverse is 15
```

---

## 🎯 Use Cases

### 1. Cryptographic Applications

#### RSA Key Generation Verification
```bash
# In RSA, we need gcd(e, φ(n)) = 1 and d such that e×d ≡ 1 (mod φ(n))
# Example: e = 3, φ(n) = 20
modarithm inverse --number 3 --modulus 20
# Output: 7
# Verification: (3 × 7) mod 20 = 21 mod 20 = 1
```

#### Simple Cipher Decryption Keys
```bash
# For affine cipher with encryption key a = 5, alphabet size 26
modarithm inverse --number 5 --modulus 26
# Output: 21
# Decryption key is 21
```

### 2. Solving Linear Congruences

#### Solve ax ≡ b (mod m)
```bash
# Solve 5x ≡ 3 (mod 7)
# Step 1: Find inverse of 5 mod 7
modarithm inverse --number 5 --modulus 7
# Output: 3

# Step 2: Multiply both sides by inverse
# x ≡ 3 × 3 ≡ 9 ≡ 2 (mod 7)
# Solution: x = 2
```

### 3. Modular Division

#### Compute a/b mod m = a × b⁻¹ mod m
```bash
# Compute 15/7 mod 26
# Step 1: Find inverse of 7 mod 26
modarithm inverse --number 7 --modulus 26
# Output: 15

# Step 2: Calculate 15 × 15 mod 26
# Result: 225 mod 26 = 17
```

---

## 🔧 Advanced Examples

### Scripting Integration

#### Bash Script for Modular Division
```bash
#!/bin/bash

modular_divide() {
    local numerator=$1
    local denominator=$2
    local modulus=$3
    
    # Check if inverse exists
    inverse=$(modarithm inverse --number $denominator --modulus $modulus --json)
    exists=$(echo "$inverse" | jq -r '.exists')
    
    if [ "$exists" = "true" ]; then
        inv_value=$(echo "$inverse" | jq -r '.inverse')
        result=$(( (numerator * inv_value) % modulus ))
        echo "$numerator/$denominator ≡ $result (mod $modulus)"
    else
        echo "Division not possible: gcd($denominator, $modulus) ≠ 1"
    fi
}

# Usage
modular_divide 15 7 26
# Output: 15/7 ≡ 17 (mod 26)
```

#### Python Integration for Batch Processing
```python
import subprocess
import json

def batch_inverse(numbers, modulus):
    results = []
    for num in numbers:
        result = subprocess.run([
            'modarithm', 'inverse', 
            '--number', str(num), 
            '--modulus', str(modulus), 
            '--json'
        ], capture_output=True, text=True)
        
        data = json.loads(result.stdout)
        results.append({
            'number': num,
            'inverse': data.get('inverse'),
            'exists': data.get('exists', False)
        })
    
    return results

# Find inverses of multiple numbers mod 17
numbers = [2, 3, 5, 7, 11, 13]
results = batch_inverse(numbers, 17)

for r in results:
    if r['exists']:
        print(f"{r['number']}⁻¹ ≡ {r['inverse']} (mod 17)")
    else:
        print(f"{r['number']} has no inverse mod 17")
```

### Cryptographic Examples

#### Affine Cipher Implementation
```bash
#!/bin/bash

# Affine cipher: E(x) = (ax + b) mod m, D(y) = a⁻¹(y - b) mod m
encrypt_affine() {
    local plaintext_num=$1
    local a=$2
    local b=$3
    local m=$4
    
    echo $(( (a * plaintext_num + b) % m ))
}

decrypt_affine() {
    local ciphertext_num=$1
    local a=$2
    local b=$3
    local m=$4
    
    # Find inverse of a mod m
    a_inv=$(modarithm inverse --number $a --modulus $m --json | jq -r '.inverse')
    
    if [ "$a_inv" != "null" ]; then
        echo $(( (a_inv * (ciphertext_num - b)) % m ))
    else
        echo "Error: $a has no inverse mod $m"
    fi
}

# Example: a=3, b=7, m=26 (alphabet)
# Encrypt letter 'H' (position 7)
cipher=$(encrypt_affine 7 3 7 26)
echo "Encrypted: $cipher"

# Decrypt
plain=$(decrypt_affine $cipher 3 7 26)
echo "Decrypted: $plain"
```

---

## ⚠️ Edge Cases and Considerations

### When Inverse Doesn't Exist

#### Common Cases
```bash
# Even number mod even number
modarithm inverse --number 2 --modulus 4
# Output: No inverse exists (gcd(2, 4) = 2 ≠ 1)

# Number sharing factors with modulus
modarithm inverse --number 6 --modulus 15
# Output: No inverse exists (gcd(6, 15) = 3 ≠ 1)
```

### Special Values

#### Inverse of 1
```bash
modarithm inverse --number 1 --modulus 7
# Output: 1 (1 is its own inverse in any modulus)
```

#### Large Modulus
```bash
# Works efficiently with large numbers
modarithm inverse --number 12345 --modulus 67890
```

### Performance Considerations
- **Time Complexity:** O(log min(a, m)) - same as GCD
- **Space Complexity:** O(1) - constant space
- **Precision:** Limited by integer size (typically 64-bit)

---

## 🧪 Mathematical Properties

### Properties of Modular Inverse

1. **Uniqueness:** If the inverse exists, it's unique modulo m
2. **Multiplicative:** `(ab)⁻¹ ≡ a⁻¹b⁻¹ (mod m)`
3. **Self-inverse:** Some numbers are their own inverse: `a⁻¹ ≡ a (mod m)`
4. **Inverse of inverse:** `(a⁻¹)⁻¹ ≡ a (mod m)`

### Finding Self-Inverses

#### Numbers that are their own inverse
```bash
# Find x such that x² ≡ 1 (mod m)
# For m = 8: check 1, 3, 5, 7
modarithm inverse --number 1 --modulus 8  # Output: 1
modarithm inverse --number 3 --modulus 8  # Output: 3
modarithm inverse --number 5 --modulus 8  # Output: 5
modarithm inverse --number 7 --modulus 8  # Output: 7
```

### Verification Examples

#### Verify Multiplicative Property
```bash
# Verify (ab)⁻¹ ≡ a⁻¹b⁻¹ (mod m)
# Let a=3, b=5, m=7
# ab = 15 ≡ 1 (mod 7)

modarithm inverse --number 1 --modulus 7   # (ab)⁻¹ = 1⁻¹ = 1
modarithm inverse --number 3 --modulus 7   # a⁻¹ = 5
modarithm inverse --number 5 --modulus 7   # b⁻¹ = 3

# Check: a⁻¹b⁻¹ = 5×3 = 15 ≡ 1 (mod 7) ✓
```

---

## 🔗 Related Commands

- **[gcd-lcm](gcd-lcm)** - Check coprimality condition for inverse existence
- **[congruence](congruence)** - Solve linear congruences using inverses
- **[modexp](modexp)** - Verify inverse calculation with exponentiation

---

## 📖 Mathematical References

- **Elementary Number Theory** by David Burton - Extended Euclidean Algorithm
- **Introduction to Modern Cryptography** by Katz & Lindell - Modular arithmetic in cryptography
- **A Computational Introduction to Number Theory and Algebra** by Shoup - Algorithmic aspects

---

## 💡 Tips and Tricks

1. **Always check existence** before using inverse in calculations
2. **Use JSON output** for error handling in scripts
3. **Verify results** by multiplication: `a × a⁻¹ ≡ 1 (mod m)`
4. **Cache inverses** for repeated calculations in the same modulus
5. **Consider alternative methods** when inverse doesn't exist

---

*Unlock the power of modular division with inverse calculations!* 🔑✨
