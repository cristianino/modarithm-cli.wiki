# Commands Reference

This section provides detailed documentation for all available commands in Modarithm CLI. Each command focuses on specific aspects of modular arithmetic and number theory.

## 🔢 Available Commands

### Core Mathematical Operations

#### [multiples](Commands/multiples)
Generate multiples with flexible grouping and limits. Perfect for exploring patterns in modular arithmetic and finding specific multiples within ranges.

**Key Features:**
- Generate multiples of any number
- Set custom limits and ranges
- Group results for better visualization
- JSON output support

---

#### [gcd-lcm](Commands/gcd-lcm)
Calculate Greatest Common Divisor (GCD) and Least Common Multiple (LCM) for multiple numbers.

**Key Features:**
- Support for multiple numbers
- Extended Euclidean algorithm
- Step-by-step calculations
- Practical applications in cryptography

---

#### [inverse](Commands/inverse)
Find modular multiplicative inverses using the Extended Euclidean Algorithm.

**Key Features:**
- Modular inverse calculations
- Extended Euclidean algorithm implementation
- Error handling for non-invertible elements
- Applications in cryptographic systems

---

#### [modexp](Commands/modexp)
Perform fast modular exponentiation using efficient algorithms.

**Key Features:**
- Binary exponentiation method
- Support for large numbers
- Optimized for cryptographic operations
- Step-by-step calculation display

---

#### [congruence](Commands/congruence)
Solve and check linear congruences in modular arithmetic.

**Key Features:**
- Linear congruence solving
- Solution verification
- Multiple solution handling
- Educational step-by-step process

---

## 🚀 Quick Start

Each command comes with comprehensive help and examples. Use the `--help` flag with any command to see detailed usage information:

```bash
modarithm <command> --help
```

## 📊 Output Formats

All commands support:
- **Human-readable output** - Clear, formatted results with explanations
- **JSON output** - Structured data for scripts and integration (use `--json` flag)

## 🔗 Related Resources

- **[Getting Started](Getting-Started)** - Installation and basic usage
- **[Cookbook](Cookbook)** - Practical examples and recipes
- **[JSON Output](JSON-Output)** - Understanding JSON response formats
- **[Development Guide](Dev-Guide)** - Contributing and development setup

---

## 📚 Mathematical Background

These commands implement fundamental algorithms from number theory and modular arithmetic:

- **Euclidean Algorithm** - For GCD calculations
- **Extended Euclidean Algorithm** - For modular inverses
- **Binary Exponentiation** - For efficient modular exponentiation
- **Linear Congruence Theory** - For solving modular equations

Each command documentation includes the mathematical foundations and practical applications of these algorithms.
