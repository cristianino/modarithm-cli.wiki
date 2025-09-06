# JSON Output Format

Modarithm CLI supports structured JSON output for all commands, making it easy to integrate with scripts, APIs, and other tools. This guide explains the JSON output format for each command.

## 🔧 Enabling JSON Output

Add the `--json` flag to any command to get structured JSON output:

```bash
# Regular output
modarithm multiples --n 5 --limit 3
# Output: [-15 -10 -5 0 5 10 15]

# JSON output
modarithm multiples --n 5 --limit 3 --json
# Output: {"all": [-15, -10, -5, 0, 5, 10, 15], "negatives": [-15, -10, -5], "zero": 0, "positives": [5, 10, 15]}
```

---

## 📊 Command-Specific JSON Formats

### 1. Multiples Command

#### Single Number - All Groups
```bash
modarithm multiples --n 7 --limit 3 --json
```

**Output:**
```json
{
  "all": [-21, -14, -7, 0, 7, 14, 21],
  "negatives": [-21, -14, -7],
  "zero": 0,
  "positives": [7, 14, 21]
}
```

**Fields:**
- `all`: Complete ordered sequence (negative → zero → positive)
- `negatives`: Array of negative multiples
- `zero`: Always 0 (for consistency)
- `positives`: Array of positive multiples

#### Single Number - Specific Group
```bash
modarithm multiples --n 7 --limit 3 --group pos --json
```

**Output:**
```json
[7, 14, 21]
```

**Note:** When using `--group` with a single number, output is a simple array.

#### Multiple Numbers - Matrix Output
```bash
modarithm multiples --n 3,5,7 --limit 2 --group all --json
```

**Output:**
```json
{
  "group": "all",
  "matrix": [
    [-6, -3, 0, 3, 6],
    [-10, -5, 0, 5, 10],
    [-14, -7, 0, 7, 14]
  ],
  "n_values": [3, 5, 7]
}
```

**Fields:**
- `group`: The requested group ("all", "pos", "neg", "zero")
- `matrix`: 2D array where each row corresponds to an n value
- `n_values`: Array of the input n values

#### Asymmetric Limits
```bash
modarithm multiples --n 5 --limitNeg 2 --limitPos 3 --json
```

**Output:**
```json
{
  "all": [-10, -5, 0, 5, 10, 15],
  "negatives": [-10, -5],
  "zero": 0,
  "positives": [5, 10, 15]
}
```

### 2. GCD Command

```bash
modarithm gcd --numbers "48,18" --json
```

**Output:**
```json
{
  "numbers": [48, 18],
  "result": 6,
  "algorithm": "euclidean"
}
```

**Fields:**
- `numbers`: Input numbers array
- `result`: The calculated GCD
- `algorithm`: Algorithm used ("euclidean")

#### Multiple Numbers
```bash
modarithm gcd --numbers "12,18,24" --json
```

**Output:**
```json
{
  "numbers": [12, 18, 24],
  "result": 6,
  "algorithm": "euclidean",
  "steps": [
    {"gcd_of": [12, 18], "result": 6},
    {"gcd_of": [6, 24], "result": 6}
  ]
}
```

### 3. LCM Command

```bash
modarithm lcm --numbers "12,18" --json
```

**Output:**
```json
{
  "numbers": [12, 18],
  "result": 36,
  "gcd": 6,
  "formula": "LCM(a,b) = |a*b| / GCD(a,b)"
}
```

**Fields:**
- `numbers`: Input numbers array
- `result`: The calculated LCM
- `gcd`: The GCD used in calculation
- `formula`: Mathematical formula reference

### 4. Modular Exponentiation (modexp)

```bash
modarithm modexp --base 3 --exponent 4 --modulus 5 --json
```

**Output:**
```json
{
  "base": 3,
  "exponent": 4,
  "modulus": 5,
  "result": 1,
  "calculation": "3^4 mod 5 = 1",
  "algorithm": "binary_exponentiation"
}
```

**Fields:**
- `base`, `exponent`, `modulus`: Input parameters
- `result`: Final result
- `calculation`: Human-readable representation
- `algorithm`: Algorithm used

### 5. Modular Inverse

```bash
modarithm inverse --number 3 --modulus 7 --json
```

**Output (when inverse exists):**
```json
{
  "number": 3,
  "modulus": 7,
  "inverse": 5,
  "exists": true,
  "verification": "3 * 5 ≡ 1 (mod 7)",
  "gcd": 1
}
```

**Output (when inverse doesn't exist):**
```json
{
  "number": 6,
  "modulus": 9,
  "inverse": null,
  "exists": false,
  "reason": "gcd(6, 9) = 3 ≠ 1",
  "gcd": 3
}
```

**Fields:**
- `number`, `modulus`: Input parameters
- `inverse`: The inverse value (null if doesn't exist)
- `exists`: Boolean indicating if inverse exists
- `verification`: Mathematical verification (when exists)
- `reason`: Explanation when inverse doesn't exist
- `gcd`: GCD of number and modulus

### 6. Congruence Check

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

**Fields:**
- `a`, `b`, `modulus`: Input parameters
- `congruent`: Boolean result
- `a_residue`, `b_residue`: Canonical residues
- `statement`: Mathematical statement

---

## 🛠️ Using JSON Output in Scripts

### Bash Scripting with jq

```bash
#!/bin/bash

# Extract specific values
result=$(modarithm gcd --numbers "48,18" --json)
gcd_value=$(echo "$result" | jq '.result')
echo "GCD is: $gcd_value"

# Process arrays
multiples=$(modarithm multiples --n 5 --limit 3 --group pos --json)
echo "$multiples" | jq '.[]' | while read multiple; do
    echo "Multiple: $multiple"
done
```

### Python Integration

```python
import subprocess
import json

def get_gcd(a, b):
    result = subprocess.run(
        ['modarithm', 'gcd', '--numbers', f'{a},{b}', '--json'],
        capture_output=True, text=True
    )
    data = json.loads(result.stdout)
    return data['result']

def get_multiples(n, limit):
    result = subprocess.run(
        ['modarithm', 'multiples', '--n', str(n), '--limit', str(limit), '--json'],
        capture_output=True, text=True
    )
    data = json.loads(result.stdout)
    return data

# Usage
gcd = get_gcd(48, 18)
print(f"GCD: {gcd}")

multiples = get_multiples(7, 3)
print(f"Positive multiples: {multiples['positives']}")
```

### JavaScript/Node.js Integration

```javascript
const { exec } = require('child_process');
const util = require('util');
const execPromise = util.promisify(exec);

async function getModularInverse(number, modulus) {
    try {
        const { stdout } = await execPromise(
            `modarithm inverse --number ${number} --modulus ${modulus} --json`
        );
        return JSON.parse(stdout);
    } catch (error) {
        console.error('Error:', error);
        return null;
    }
}

// Usage
getModularInverse(3, 7).then(result => {
    if (result && result.exists) {
        console.log(`Inverse of ${result.number} mod ${result.modulus} is ${result.inverse}`);
    } else {
        console.log('Inverse does not exist');
    }
});
```

---

## 📈 Advanced JSON Processing

### Combining Multiple Commands

```bash
#!/bin/bash

# Find GCD and LCM, then verify relationship
numbers="12,18"
gcd_result=$(modarithm gcd --numbers "$numbers" --json)
lcm_result=$(modarithm lcm --numbers "$numbers" --json)

gcd_val=$(echo "$gcd_result" | jq '.result')
lcm_val=$(echo "$lcm_result" | jq '.result')

# Extract individual numbers
a=$(echo "$gcd_result" | jq '.numbers[0]')
b=$(echo "$gcd_result" | jq '.numbers[1]')

# Verify: GCD × LCM = |a × b|
product=$((gcd_val * lcm_val))
expected=$((a * b))

echo "GCD($a, $b) = $gcd_val"
echo "LCM($a, $b) = $lcm_val"
echo "GCD × LCM = $product"
echo "a × b = $expected"
echo "Relationship verified: $([ $product -eq $expected ] && echo 'true' || echo 'false')"
```

### Matrix Processing

```bash
# Process matrix output for analysis
result=$(modarithm multiples --n 2,3,5 --limit 4 --group pos --json)

echo "$result" | jq '.matrix[] | length' | while read length; do
    echo "Row has $length elements"
done

# Find common multiples (intersection)
echo "$result" | jq -r '
    .matrix[0] as $first |
    .matrix[1] as $second |
    .matrix[2] as $third |
    ($first | map(select(. as $item | $second | contains([$item]) and $third | contains([$item]))))[]
'
```

---

## 🚨 Error Handling

### Error Response Format

When an error occurs, JSON output includes error information:

```bash
modarithm inverse --number 6 --modulus 9 --json
```

**Error Output:**
```json
{
  "number": 6,
  "modulus": 9,
  "inverse": null,
  "exists": false,
  "error": "Modular inverse does not exist",
  "reason": "gcd(6, 9) = 3 ≠ 1",
  "gcd": 3
}
```

### Validation Errors

```bash
modarithm multiples --n 0 --limit -1 --json
```

**Output:**
```json
{
  "error": "Invalid input",
  "details": "Limit must be non-negative",
  "provided_limit": -1
}
```

---

## 💡 Best Practices

### 1. Always Check for Errors
```bash
result=$(modarithm gcd --numbers "0,0" --json)
if echo "$result" | jq -e '.error' > /dev/null; then
    echo "Error occurred: $(echo "$result" | jq -r '.error')"
    exit 1
fi
```

### 2. Use Appropriate Field Access
```bash
# For single values
value=$(echo "$result" | jq -r '.result')

# For arrays
echo "$result" | jq -r '.positives[]'

# For nested structures
echo "$result" | jq -r '.matrix[0][1]'
```

### 3. Handle Missing Fields Gracefully
```bash
inverse=$(echo "$result" | jq -r '.inverse // "null"')
if [ "$inverse" = "null" ]; then
    echo "No inverse exists"
else
    echo "Inverse: $inverse"
fi
```

---

## 🔗 Related Resources

- **[Getting Started](Getting-Started)** - Basic usage and installation
- **[Commands Reference](Commands)** - Detailed command documentation
- **[Cookbook](Cookbook)** - Practical examples and recipes

---

*Master JSON output to unlock the full power of Modarithm CLI in your scripts and applications!* 🚀
