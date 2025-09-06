# multiples Command

Generate multiples of numbers with flexible grouping, limits, and output formats. Perfect for exploring arithmetic sequences and understanding divisibility patterns.

## 📝 Syntax

```bash
modarithm multiples --n <numbers> [options]
```

## ��️ Parameters

### Required Parameters

- `--n <numbers>` - Number(s) to generate multiples for
  - Single number: `--n 5`
  - Multiple numbers: `--n 3,5,7` (comma-separated)

### Optional Parameters

#### Limit Options
- `--limit <count>` - Generate `count` multiples in each direction (default: 5)
- `--limitNeg <count>` - Specific limit for negative multiples
- `--limitPos <count>` - Specific limit for positive multiples

#### Grouping Options
- `--group <type>` - Filter output by group (default: `all`)
  - `all` - All multiples (negative, zero, positive)
  - `neg` - Only negative multiples
  - `zero` - Only zero
  - `pos` - Only positive multiples

#### Output Options
- `--json` - Output in JSON format
- `--help` - Show command help

---

## 🌟 Examples

### Basic Usage

#### Single Number - All Multiples
```bash
modarithm multiples --n 5 --limit 3
```
**Output:**
```
[-15 -10 -5 0 5 10 15]
```

#### Multiple Numbers - Matrix Output
```bash
modarithm multiples --n 3,5,7 --limit 2
```
**Output:**
```
[-6 -3 0 3 6]
[-10 -5 0 5 10]
[-14 -7 0 7 14]
```

### Grouping Examples

#### Only Positive Multiples
```bash
modarithm multiples --n 6 --limit 4 --group pos
```
**Output:**
```
[6 12 18 24]
```

#### Only Negative Multiples
```bash
modarithm multiples --n 7 --limit 3 --group neg
```
**Output:**
```
[-21 -14 -7]
```

#### Only Zero
```bash
modarithm multiples --n 5 --group zero
```
**Output:**
```
0
```

### Asymmetric Limits

#### Different Limits for Positive and Negative
```bash
modarithm multiples --n 4 --limitNeg 2 --limitPos 5
```
**Output:**
```
[-8 -4 0 4 8 12 16 20]
```

#### Only Positive with Custom Limit
```bash
modarithm multiples --n 3 --limitPos 6 --limitNeg 0
```
**Output:**
```
[0 3 6 9 12 15 18]
```

### JSON Output Examples

#### Single Number JSON
```bash
modarithm multiples --n 7 --limit 2 --json
```
**Output:**
```json
{
  "all": [-14, -7, 0, 7, 14],
  "negatives": [-14, -7],
  "zero": 0,
  "positives": [7, 14]
}
```

#### Specific Group JSON
```bash
modarithm multiples --n 5 --limit 3 --group pos --json
```
**Output:**
```json
[5, 10, 15]
```

#### Matrix JSON Output
```bash
modarithm multiples --n 2,3,5 --limit 3 --group all --json
```
**Output:**
```json
{
  "group": "all",
  "matrix": [
    [-6, -4, -2, 0, 2, 4, 6],
    [-9, -6, -3, 0, 3, 6, 9],
    [-15, -10, -5, 0, 5, 10, 15]
  ],
  "n_values": [2, 3, 5]
}
```

---

## 🧮 Mathematical Background

### Definition
The multiples of an integer `n` are all integers of the form `k × n` where `k` is any integer.

**Mathematical notation:** `M(n) = {k × n : k ∈ ℤ}`

### Properties

1. **Zero is always a multiple** of any number: `0 × n = 0`
2. **Symmetry:** If `m` is a multiple of `n`, then `-m` is also a multiple of `n`
3. **Closure under addition:** If `a` and `b` are multiples of `n`, then `a + b` is also a multiple of `n`
4. **Divisibility:** `m` is a multiple of `n` if and only if `n` divides `m` (i.e., `m ≡ 0 (mod n)`)

### Relationship to Arithmetic Sequences
Multiples form an arithmetic sequence with:
- **First term:** `n` (for positive multiples)
- **Common difference:** `n`
- **General term:** `a_k = k × n`

---

## 🎯 Use Cases

### 1. Educational Applications

#### Understanding Divisibility
```bash
# Show multiples of 6 to understand divisibility by 6
modarithm multiples --n 6 --limit 5 --group pos
# Output: [6 12 18 24 30]
# All these numbers are divisible by 6
```

#### Exploring Number Patterns
```bash
# Compare multiples of different numbers
modarithm multiples --n 2,3,4 --limit 4 --group pos
# Helps visualize how different sequences grow
```

### 2. Problem Solving

#### Finding Common Multiples
```bash
# Generate multiples to find LCM manually
modarithm multiples --n 4 --limit 10 --group pos
modarithm multiples --n 6 --limit 10 --group pos
# Look for common values: 12, 24, 36, ...
```

#### Modular Arithmetic Exploration
```bash
# Understand residue classes
modarithm multiples --n 7 --limit 5
# Shows all numbers ≡ 0 (mod 7) in the range
```

### 3. Programming and Algorithms

#### Data Generation for Testing
```bash
# Generate test data
modarithm multiples --n 100 --limit 50 --group pos --json > test_data.json
```

#### Sequence Analysis
```bash
# Analyze arithmetic progression properties
modarithm multiples --n 13 --limitNeg 10 --limitPos 10 --json
```

---

## ⚠️ Edge Cases and Considerations

### Special Values

#### Zero as Input
```bash
modarithm multiples --n 0 --limit 3
# Output: [0 0 0 0 0 0 0]
# All multiples of 0 are 0
```

#### Negative Numbers
```bash
modarithm multiples --n -5 --limit 2
# Output: [10 5 0 -5 -10]
# Multiples maintain the sign pattern
```

### Large Numbers
```bash
# The command handles large numbers efficiently
modarithm multiples --n 999999 --limit 3 --group pos
# Works well with Go's integer precision
```

### Performance Considerations

- **Memory usage:** Linear with the number of multiples generated
- **Time complexity:** O(limit × count_of_n_values)
- **JSON overhead:** Slightly slower for large datasets due to formatting

---

## 🔧 Advanced Usage

### Scripting Integration

#### Bash Script Example
```bash
#!/bin/bash

# Find multiples in a range
n=7
limit=20
multiples=$(modarithm multiples --n $n --limit $limit --group pos --json)

echo "Positive multiples of $n:"
echo "$multiples" | jq '.[]'
```

#### Python Integration
```python
import subprocess
import json

def get_multiples(n, limit, group='all'):
    result = subprocess.run([
        'modarithm', 'multiples', 
        '--n', str(n), 
        '--limit', str(limit),
        '--group', group,
        '--json'
    ], capture_output=True, text=True)
    
    return json.loads(result.stdout)

# Usage
multiples = get_multiples(5, 10, 'pos')
print(multiples)  # [5, 10, 15, 20, 25, 30, 35, 40, 45, 50]
```

### Complex Queries

#### Matrix Analysis
```bash
# Generate multiplication table format
modarithm multiples --n 1,2,3,4,5 --limit 10 --group pos --json | \
  jq '.matrix[] | @csv'
```

#### Finding Patterns
```bash
# Check for overlapping multiples
modarithm multiples --n 6,8 --limit 20 --group pos --json | \
  jq -r '.matrix[0] as $first | .matrix[1] as $second | 
         [$first, $second] | add | unique | sort'
```

---

## 🔗 Related Commands

- **[gcd-lcm](gcd-lcm)** - Find common divisors and multiples
- **[congruence](congruence)** - Check if numbers have the same remainder (are multiples of difference)
- **[modexp](modexp)** - Explore powers modulo a number

---

## 📖 Mathematical References

- **Elementary Number Theory** by David Burton - Chapter on Divisibility
- **A Friendly Introduction to Number Theory** by Joseph Silverman - Arithmetic Sequences
- **Concrete Mathematics** by Graham, Knuth, and Patashnik - Generating Functions

---

## 💡 Tips and Tricks

1. **Use JSON output** for programmatic processing
2. **Combine with other commands** to explore mathematical relationships
3. **Start with small limits** when exploring patterns
4. **Use asymmetric limits** to focus on specific ranges
5. **Matrix output** is great for comparing multiple sequences

---

*Explore the fascinating patterns in arithmetic sequences with the multiples command!* 🔢✨
