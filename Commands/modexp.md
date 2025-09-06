# modexp Command

Perform fast modular exponentiation using binary exponentiation algorithm. Essential for cryptographic computations, exploring Fermat's Little Theorem, and efficient calculation of large powers.

## 📝 Syntax

```bash
modarithm modexp --base <base> --exponent <exp> --modulus <mod>
```

## 🎛️ Parameters

### Required Parameters
- `--base <base>` - The base number
- `--exponent <exp>` - The exponent (power)
- `--modulus <mod>` - The modulus

### Optional Parameters
- `--json` - Output in JSON format
- `--help` - Show command help

---

## 🌟 Examples

### Basic Usage

#### Simple Modular Exponentiation
```bash
modarithm modexp --base 3 --exponent 4 --modulus 5
# Output: 1
# Calculation: 3^4 = 81, 81 mod 5 = 1
```

#### Large Exponents
```bash
modarithm modexp --base 5 --exponent 117 --modulus 19
# Output: 1
# Efficiently computed without calculating 5^117 directly
```

### JSON Output

```bash
modarithm modexp --base 2 --exponent 10 --modulus 7 --json
```
**Output:**
```json
{
  "base": 2,
  "exponent": 10,
  "modulus": 7,
  "result": 2,
  "calculation": "2^10 mod 7 = 2",
  "algorithm": "binary_exponentiation"
}
```

---

## 🧮 Mathematical Background

### Definition
Modular exponentiation computes `base^exponent mod modulus` efficiently.

### Algorithm: Binary Exponentiation (Exponentiation by Squaring)
Based on the binary representation of the exponent:
- If exponent is even: `a^n = (a^(n/2))^2`
- If exponent is odd: `a^n = a × a^(n-1)`

#### Example: 3^13 mod 5
```
13 = 8 + 4 + 1 = 2³ + 2² + 2⁰
3^13 = 3^(8+4+1) = 3^8 × 3^4 × 3^1

3^1 = 3 mod 5 = 3
3^2 = 9 mod 5 = 4
3^4 = 16 mod 5 = 1
3^8 = 1 mod 5 = 1

Result: 3 × 1 × 1 = 3 mod 5
```

### Time Complexity
O(log exponent) - dramatically faster than repeated multiplication

---

## 🎯 Use Cases

### 1. Cryptographic Applications

#### RSA Encryption/Decryption
```bash
# RSA encryption: c = m^e mod n
modarithm modexp --base 123 --exponent 3 --modulus 3233
# Efficient even with large modulus

# RSA decryption: m = c^d mod n
modarithm modexp --base 855 --exponent 2011 --modulus 3233
```

#### Diffie-Hellman Key Exchange
```bash
# Compute g^x mod p where g is generator, x is private key, p is prime
modarithm modexp --base 5 --exponent 23 --modulus 23
```

### 2. Number Theory Exploration

#### Fermat's Little Theorem
```bash
# For prime p and a not divisible by p: a^(p-1) ≡ 1 (mod p)
modarithm modexp --base 3 --exponent 6 --modulus 7
# Output: 1 (since 7 is prime and gcd(3,7)=1)
```

#### Finding Multiplicative Order
```bash
# Find the order of 2 modulo 7 (smallest k where 2^k ≡ 1)
modarithm modexp --base 2 --exponent 1 --modulus 7  # 2
modarithm modexp --base 2 --exponent 2 --modulus 7  # 4
modarithm modexp --base 2 --exponent 3 --modulus 7  # 1
# Order of 2 mod 7 is 3
```

---

## 🔧 Advanced Examples

### Scripting Integration

#### Bash Script for Power Sequence
```bash
#!/bin/bash

power_sequence() {
    local base=$1
    local modulus=$2
    local max_exp=${3:-20}
    
    echo "Powers of $base modulo $modulus:"
    for ((i=1; i<=max_exp; i++)); do
        result=$(modarithm modexp --base $base --exponent $i --modulus $modulus)
        echo "$base^$i ≡ $result (mod $modulus)"
        
        # Stop if we find the period (result = 1)
        if [ $result -eq 1 ] && [ $i -gt 1 ]; then
            echo "Multiplicative order: $i"
            break
        fi
    done
}

# Usage
power_sequence 3 7 10
```

#### Python Integration for Cryptographic Operations
```python
import subprocess
import json

def modular_power(base, exponent, modulus):
    result = subprocess.run([
        'modarithm', 'modexp',
        '--base', str(base),
        '--exponent', str(exponent), 
        '--modulus', str(modulus),
        '--json'
    ], capture_output=True, text=True)
    
    data = json.loads(result.stdout)
    return data['result']

def rsa_encrypt(message, public_exponent, modulus):
    return modular_power(message, public_exponent, modulus)

def rsa_decrypt(ciphertext, private_exponent, modulus):
    return modular_power(ciphertext, private_exponent, modulus)

# Example RSA operations
n = 3233  # modulus
e = 17    # public exponent
d = 2753  # private exponent

message = 123
ciphertext = rsa_encrypt(message, e, n)
decrypted = rsa_decrypt(ciphertext, d, n)

print(f"Original: {message}")
print(f"Encrypted: {ciphertext}")
print(f"Decrypted: {decrypted}")
```

---

## ⚠️ Edge Cases and Considerations

### Special Exponents

#### Zero Exponent
```bash
modarithm modexp --base 5 --exponent 0 --modulus 7
# Output: 1 (anything to power 0 is 1)
```

#### Negative Exponents
```bash
# a^(-n) mod m = (a^(-1))^n mod m
# First find modular inverse, then raise to positive power
```

### Large Numbers
```bash
# Efficiently handles very large numbers
modarithm modexp --base 999999 --exponent 888888 --modulus 777777
```

### Performance Characteristics
- **Time Complexity:** O(log exponent)
- **Space Complexity:** O(1)
- **Memory Usage:** Constant, regardless of exponent size
- **Precision:** Limited by integer type size

---

## 🧪 Mathematical Properties and Verification

### Properties of Modular Exponentiation

1. **Multiplicative:** `(ab)^n ≡ a^n × b^n (mod m)`
2. **Additive exponents:** `a^(x+y) ≡ a^x × a^y (mod m)`
3. **Power of power:** `(a^x)^y ≡ a^(xy) (mod m)`

### Verification Examples

#### Test Multiplicative Property
```bash
# Verify (ab)^n ≡ a^n × b^n (mod m)
# Let a=2, b=3, n=4, m=7
modarithm modexp --base 6 --exponent 4 --modulus 7   # (2×3)^4 mod 7
modarithm modexp --base 2 --exponent 4 --modulus 7   # 2^4 mod 7 = 2
modarithm modexp --base 3 --exponent 4 --modulus 7   # 3^4 mod 7 = 4
# Check: 2 × 4 = 8 ≡ 1 (mod 7) matches first result
```

#### Explore Fermat's Little Theorem
```bash
# For prime p=13, test a^12 ≡ 1 (mod 13) for various a
for a in {2..12}; do
    result=$(modarithm modexp --base $a --exponent 12 --modulus 13)
    echo "$a^12 ≡ $result (mod 13)"
done
# All should output 1
```

---

## 🔗 Related Commands

- **[inverse](inverse)** - Verify inverse by checking a × a⁻¹ ≡ 1
- **[gcd-lcm](gcd-lcm)** - Check coprimality for Fermat's Little Theorem
- **[congruence](congruence)** - Solve exponential congruences

---

## 💡 Tips and Tricks

1. **Use for large computations** - Much faster than repeated multiplication
2. **Explore number theory** - Perfect for testing theorems
3. **Cryptographic applications** - Essential for RSA and other systems
4. **Pattern finding** - Discover multiplicative orders and cycles
5. **Combine with other commands** - Build complex mathematical explorations

---

*Harness the power of efficient exponentiation for cryptography and number theory!* ⚡��
