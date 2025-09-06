# Getting Started with Modarithm CLI

This guide will help you install and start using Modarithm CLI for exploring modular arithmetic concepts.

## 📥 Installation

### Option 1: Download Pre-built Binary (Recommended)

[![Latest Release](https://img.shields.io/github/v/release/cristianino/modarithm-cli?style=for-the-badge&logo=github&color=blue)](https://github.com/cristianino/modarithm-cli/releases/latest)

> **🚀 Ready to use! No compilation needed.**

#### Choose Your Platform:

| Platform | Download Link |
|----------|---------------|
| **Linux x64** | [�� Download](https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-linux-amd64.tar.gz) |
| **Linux ARM64** | [📥 Download](https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-linux-arm64.tar.gz) |
| **macOS Intel** | [📥 Download](https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-darwin-amd64.tar.gz) |
| **macOS Apple Silicon** | [📥 Download](https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-darwin-arm64.tar.gz) |
| **Windows x64** | [📥 Download](https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-windows-amd64.zip) |

#### Installation Steps:

**🐧 Linux / macOS:**
```bash
# 1. Download and extract (replace URL with your platform)
wget https://github.com/cristianino/modarithm-cli/releases/latest/download/modarithm-v1.0.0-linux-amd64.tar.gz
tar -xzf modarithm-v1.0.0-linux-amd64.tar.gz

# 2. Install system-wide (optional)
sudo mv modarithm-v1.0.0-linux-amd64 /usr/local/bin/modarithm

# 3. Test installation
modarithm --help
```

**🪟 Windows:**
1. Download the `.zip` file for Windows
2. Extract the archive 
3. Add to PATH or move `modarithm.exe` to a directory in your PATH
4. Test by opening Command Prompt and running `modarithm --help`

### Option 2: Build from Source

```bash
# Requirements: Go 1.22+
git clone https://github.com/cristianino/modarithm-cli.git
cd modarithm-cli
go mod tidy
make build
./modarithm --help
```

### Option 3: Install with Go

```bash
go install github.com/cristianino/modarithm-cli@latest
modarithm-cli --help
```

### ✅ Verify Installation

```bash
# Check version
modarithm --version

# Verify download integrity (optional)
wget https://github.com/cristianino/modarithm-cli/releases/latest/download/checksums.txt
sha256sum -c checksums.txt --ignore-missing
```

---

## 🚀 First Steps

### 1. Basic Commands

Get familiar with the available commands:

```bash
# Show all available commands
modarithm --help

# Get help for a specific command
modarithm multiples --help
modarithm gcd --help
```

### 2. Simple Examples

Try these basic operations to get started:

#### Greatest Common Divisor (GCD)
```bash
# Find GCD of two numbers
modarithm gcd --numbers "48,18"
# Output: 6

# GCD of multiple numbers
modarithm gcd --numbers "12,18,24"
# Output: 6
```

#### Least Common Multiple (LCM)
```bash
# Find LCM of two numbers
modarithm lcm --numbers "4,6"
# Output: 12

# LCM of multiple numbers
modarithm lcm --numbers "4,6,8"
# Output: 24
```

#### Generate Multiples
```bash
# Basic multiples generation
modarithm multiples --n 5 --limit 3
# Output: [-15 -10 -5 0 5 10 15]

# Only positive multiples
modarithm multiples --n 5 --limit 3 --group pos
# Output: [5 10 15]
```

#### Modular Operations
```bash
# Modular exponentiation
modarithm modexp --base 3 --exponent 4 --modulus 5
# Output: 1

# Modular inverse
modarithm inverse --number 3 --modulus 7
# Output: 5
```

### 3. Understanding Output Formats

Modarithm CLI supports both human-readable and JSON output:

```bash
# Human-readable output (default)
modarithm multiples --n 7 --limit 2
# Output: [-14 -7 0 7 14]

# JSON structured output
modarithm multiples --n 7 --limit 2 --json
# Output: {"all": [-14, -7, 0, 7, 14], "negatives": [-14, -7], "zero": 0, "positives": [7, 14]}
```

---

## 🎯 Common Use Cases

### 1. Educational Scenarios

**Learning GCD and LCM relationships:**
```bash
# Demonstrate GCD × LCM = |a × b|
modarithm gcd --numbers "12,18"  # Result: 6
modarithm lcm --numbers "12,18"  # Result: 36
# Verify: 6 × 36 = 216 = 12 × 18
```

**Understanding modular arithmetic:**
```bash
# Check if numbers are congruent
modarithm congruence --a 45 --b 9 --mod 6
# Output: 45 ≡ 9 (mod 6)? true

# Find patterns in modular exponentiation
modarithm modexp --base 2 --exponent 10 --modulus 7
# Explore how powers cycle in modular arithmetic
```

### 2. Problem Solving

**Finding when events coincide:**
```bash
# Event A every 15 minutes, Event B every 25 minutes
modarithm lcm --numbers "15,25"
# Answer: They coincide every 75 minutes
```

**Simplifying fractions:**
```bash
# Simplify 84/30
modarithm gcd --numbers "84,30"  # GCD = 6
# Simplified: (84÷6)/(30÷6) = 14/5
```

**Gear alignment problems:**
```bash
# Two gears with 12 and 18 teeth
modarithm lcm --numbers "12,18"
# They align every 36 teeth rotations
```

---

## 📖 Next Steps

Now that you have Modarithm CLI installed and working:

1. **[Explore the Cookbook](Cookbook)** - Practical recipes and real-world examples
2. **[Learn JSON Output](JSON-Output)** - Understand structured output format
3. **[Browse Commands](Commands)** - Detailed documentation for each command
4. **[Check the Roadmap](Roadmap)** - See what's coming next

---

## 🆘 Troubleshooting

### Common Issues

**Command not found:**
- Ensure the binary is in your PATH
- Try using the full path to the executable
- On macOS/Linux, make sure the file is executable: `chmod +x modarithm`

**Permission denied (Linux/macOS):**
```bash
chmod +x modarithm
```

**Large number calculations:**
- Modarithm CLI handles large integers efficiently
- For extremely large numbers, consider the computational limits mentioned in our mathematical documentation

### Getting Help

- **[Report Issues](https://github.com/cristianino/modarithm-cli/issues)** - Bug reports and feature requests
- **[GitHub Discussions](https://github.com/cristianino/modarithm-cli/discussions)** - Community support
- **[Mathematical Documentation](https://github.com/cristianino/modarithm-cli/blob/main/MATH_FORMULAS.md)** - Deep dive into algorithms

---

## 🎉 Welcome to Modular Arithmetic!

You're now ready to explore the fascinating world of modular arithmetic with Modarithm CLI. Happy calculating! 🧮✨

---

## 🔗 Navegación Rápida

| Anterior | Inicio | Siguiente |
|----------|--------|-----------|
| - | [🏠 Home](Home) | [🍳 Cookbook](Cookbook) |

---

### 📱 ¿Te está siendo útil esta guía?

- ⭐ [Dale una estrella al proyecto](https://github.com/cristianino/modarithm-cli)
- 🐛 [Reporta un problema](https://github.com/cristianino/modarithm-cli/issues)
- 💡 [Sugiere una mejora](https://github.com/cristianino/modarithm-cli/discussions)

---

