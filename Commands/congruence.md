# congruence Command

Check and analyze modular congruence relationships. Essential for understanding equivalence classes, solving linear congruences, and exploring modular arithmetic properties.

## 📝 Syntax

```bash
modarithm congruence --a <number1> --b <number2> --mod <modulus>
```

## 🎛️ Parameters

### Required Parameters
- `--a <number1>` - First number
- `--b <number2>` - Second number  
- `--mod <modulus>` - The modulus

### Optional Parameters
- `--json` - Output in JSON format
- `--help` - Show command help

---

## 🌟 Examples

### Basic Usage

#### Numbers are Congruent
```bash
modarithm congruence --a 45 --b 9 --mod 6
# Output: 45 ≡ 9 (mod 6)? true
# Output: Canonical residues: 3, 3
```

#### Numbers are Not Congruent
```bash
modarithm congruence --a 17 --b 23 --mod 5
# Output: 17 ≡ 23 (mod 5)? false
# Output: Canonical residues: 2, 3
```

### JSON Output

#### Congruent Numbers
```bash
modarithm congruence --a 45 --b 9 --mod 6 --json
```
**Output:**
```json
{
  "a": 45,
  "b": 9,
  "modulus": 6,
  "congruent": true,
  "a_residue": 3,
  "b_residue": 3,
  "statement": "45 ≡ 9 (mod 6)"
}
```

#### Non-congruent Numbers
```bash
modarithm congruence --a 17 --b 23 --mod 5 --json
```
**Output:**
```json
{
  "a": 17,
  "b": 23,
  "modulus": 5,
  "congruent": false,
  "a_residue": 2,
  "b_residue": 3,
  "statement": "17 ≢ 23 (mod 5)"
}
```

---

## 🧮 Mathematical Background

### Definition
Two integers `a` and `b` are congruent modulo `m` if their difference is divisible by `m`:
**`a ≡ b (mod m)` if and only if `m | (a - b)`**

### Equivalent Conditions
- `a ≡ b (mod m)` ⟺ `m | (a - b)`
- `a ≡ b (mod m)` ⟺ `a mod m = b mod m`
- `a ≡ b (mod m)` ⟺ `a = b + km` for some integer `k`

### Properties of Congruence

1. **Reflexive:** `a ≡ a (mod m)`
2. **Symmetric:** If `a ≡ b (mod m)`, then `b ≡ a (mod m)`
3. **Transitive:** If `a ≡ b (mod m)` and `b ≡ c (mod m)`, then `a ≡ c (mod m)`

---

## 🎯 Use Cases

### 1. Understanding Equivalence Classes

#### Exploring Residue Classes
```bash
# All numbers ≡ 2 (mod 5)
modarithm congruence --a 2 --b 7 --mod 5    # true
modarithm congruence --a 2 --b 12 --mod 5   # true
modarithm congruence --a 2 --b 17 --mod 5   # true
modarithm congruence --a 2 --b -3 --mod 5   # true
```

#### Calendar Applications
```bash
# Days of the week (mod 7)
# If today is Wednesday (day 3), what day is it in 45 days?
modarithm congruence --a 3 --b 48 --mod 7
# 48 ≡ 6 (mod 7), so it will be Saturday (day 6)
```

### 2. Solving Linear Congruences

#### Verification of Solutions
```bash
# Verify that x = 5 solves 3x ≡ 2 (mod 7)
# Check: 3 × 5 = 15
modarithm congruence --a 15 --b 2 --mod 7
# Output: true (15 ≡ 1 (mod 7), but we want 2...)
# Actually: 15 ≡ 1 (mod 7), so x = 5 gives 3x ≡ 1 (mod 7)
```

### 3. Cryptographic Applications

#### Caesar Cipher Analysis
```bash
# Caesar cipher with shift 3: 'H' (7) → 'K' (10)
modarithm congruence --a 10 --b 10 --mod 26  # Identity check
# Verify encryption: (7 + 3) mod 26 = 10
```

---

## 🔧 Advanced Examples

### Scripting Integration

#### Bash Script for Congruence Testing
```bash
#!/bin/bash

test_congruence_sequence() {
    local base=$1
    local modulus=$2
    local count=${3:-10}
    
    echo "Testing congruence of multiples of $modulus with $base (mod $modulus):"
    
    for ((i=0; i<count; i++)); do
        test_num=$((base + i * modulus))
        result=$(modarithm congruence --a $base --b $test_num --mod $modulus --json)
        congruent=$(echo "$result" | jq -r '.congruent')
        
        if [ "$congruent" = "true" ]; then
            echo "$base ≡ $test_num (mod $modulus) ✓"
        else
            echo "$base ≢ $test_num (mod $modulus) ✗"
        fi
    done
}

# Usage
test_congruence_sequence 7 5 8
```

#### Python Integration for Systematic Analysis
```python
import subprocess
import json

def check_congruence(a, b, mod):
    result = subprocess.run([
        'modarithm', 'congruence',
        '--a', str(a),
        '--b', str(b),
        '--mod', str(mod),
        '--json'
    ], capture_output=True, text=True)
    
    return json.loads(result.stdout)

def find_congruence_class(representative, modulus, range_limit=20):
    """Find all numbers in range congruent to representative mod modulus"""
    congruent_numbers = []
    
    for num in range(-range_limit, range_limit + 1):
        result = check_congruence(representative, num, modulus)
        if result['congruent']:
            congruent_numbers.append(num)
    
    return congruent_numbers

# Example: Find all numbers ≡ 3 (mod 7) in range [-20, 20]
class_3_mod_7 = find_congruence_class(3, 7, 20)
print(f"Numbers ≡ 3 (mod 7): {class_3_mod_7}")
# Output: [-18, -11, -4, 3, 10, 17]
```

### Mathematical Exploration

#### Verifying Congruence Properties
```bash
#!/bin/bash

# Test transitivity: if a ≡ b (mod m) and b ≡ c (mod m), then a ≡ c (mod m)
test_transitivity() {
    local a=$1 b=$2 c=$3 m=$4
    
    ab=$(modarithm congruence --a $a --b $b --mod $m --json | jq -r '.congruent')
    bc=$(modarithm congruence --a $b --b $c --mod $m --json | jq -r '.congruent')
    ac=$(modarithm congruence --a $a --b $c --mod $m --json | jq -r '.congruent')
    
    echo "Testing transitivity with a=$a, b=$b, c=$c, m=$m"
    echo "a ≡ b (mod m): $ab"
    echo "b ≡ c (mod m): $bc"
    echo "a ≡ c (mod m): $ac"
    
    if [ "$ab" = "true" ] && [ "$bc" = "true" ] && [ "$ac" = "true" ]; then
        echo "✓ Transitivity verified"
    elif [ "$ab" = "false" ] || [ "$bc" = "false" ]; then
        echo "✓ Conditions not met, transitivity not applicable"
    else
        echo "✗ Transitivity failed!"
    fi
}

# Test with 15 ≡ 3 (mod 4) and 3 ≡ 7 (mod 4), so 15 ≡ 7 (mod 4)
test_transitivity 15 3 7 4
```

---

## ⚠️ Edge Cases and Considerations

### Special Values

#### Zero Modulus
```bash
# Modulus cannot be zero (undefined)
# Tool should handle this gracefully
```

#### Negative Numbers
```bash
modarithm congruence --a -7 --b 8 --mod 5
# Output: true (-7 ≡ 3 ≡ 8 ≡ 3 (mod 5))
```

#### Large Numbers
```bash
# Efficiently handles large numbers
modarithm congruence --a 123456789 --b 987654321 --mod 1000000007
```

### Performance Considerations
- **Time Complexity:** O(1) - just modular arithmetic
- **Space Complexity:** O(1) - constant space
- **Precision:** Limited by integer type size

---

## 🧪 Mathematical Applications

### Number Theory Theorems

#### Wilson's Theorem Verification
```bash
# Wilson's Theorem: (p-1)! ≡ -1 (mod p) for prime p
# For p = 5: 4! = 24
modarithm congruence --a 24 --b -1 --mod 5
# Output: true (24 ≡ 4 ≡ -1 (mod 5))
```

#### Fermat's Little Theorem Setup
```bash
# Before using a^(p-1) ≡ 1 (mod p), verify p is prime and gcd(a,p) = 1
# Then check the congruence
modarithm congruence --a 128 --b 1 --mod 7  # 2^6 mod 7
# Output: true (verifies Fermat's Little Theorem for a=2, p=7)
```

### Practical Problem Solving

#### Chinese Remainder Theorem
```bash
# Verify solution to system x ≡ 2 (mod 3), x ≡ 1 (mod 5)
# Proposed solution: x = 11
modarithm congruence --a 11 --b 2 --mod 3  # true
modarithm congruence --a 11 --b 1 --mod 5  # false (11 ≡ 1 (mod 5) is true)
```

---

## 🔗 Related Commands

- **[multiples](multiples)** - Generate numbers in the same congruence class
- **[gcd-lcm](gcd-lcm)** - Related to congruence through divisibility
- **[modexp](modexp)** - Verify exponential congruences
- **[inverse](inverse)** - Solve congruences of the form ax ≡ 1 (mod m)

---

## 📖 Mathematical References

- **Elementary Number Theory** by David Burton - Congruences and modular arithmetic
- **A Friendly Introduction to Number Theory** by Joseph Silverman - Congruence relations
- **Introduction to Number Theory** by Hardy & Wright - Classical congruence theory

---

## 💡 Tips and Tricks

1. **Use for verification** - Check solutions to modular equations
2. **Explore patterns** - Find relationships between numbers
3. **Combine with other commands** - Build complex number theory explorations
4. **Educational tool** - Understand equivalence classes visually
5. **Cryptographic verification** - Check cipher properties and relationships

---

*Master modular relationships and equivalence classes with congruence analysis!* ��🧮
