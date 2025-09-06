# Modarithm CLI Wiki

Welcome to the **official wiki** for **Modarithm CLI** - a powerful command-line tool for exploring modular arithmetic as a foundation for cryptography.

## 🎯 Quick Navigation

### 📚 **Getting Started**
- **[Getting Started](Getting-Started)** - Installation, requirements, and basic examples
- **[Cookbook](Cookbook)** - Practical recipes and real-world examples

### 📖 **User Guide**
- **[JSON Output](JSON-Output)** - Understanding structured JSON responses
- **[Commands Reference](Commands)** - Detailed documentation for all commands

### 🚀 **Development**
- **[Roadmap](Roadmap)** - Planned features and project direction
- **[Development Guide](Dev-Guide)** - Contributing, testing, and project structure

---

## 🔢 **Available Commands**

### Core Mathematical Operations
- **[multiples](Commands/multiples)** - Generate multiples with flexible grouping and limits
- **[gcd-lcm](Commands/gcd-lcm)** - Greatest Common Divisor and Least Common Multiple
- **[inverse](Commands/inverse)** - Modular multiplicative inverse calculations
- **[modexp](Commands/modexp)** - Fast modular exponentiation
- **[congruence](Commands/congruence)** - Linear congruence solving and checking

---

## ✨ **What is Modarithm CLI?**

Modarithm CLI is both an **educational journey** and a **practical toolkit** for:

- 🎓 **Learning** modular arithmetic concepts
- 🧪 **Experimenting** with number theory
- 🛠️ **Building** foundations for cryptographic applications
- 📊 **Exploring** mathematical relationships through practical examples

### Key Features

- **🚀 Ready to use** - Pre-built binaries for all major platforms
- **📈 Educational focus** - Clear explanations and mathematical foundations
- **🔬 Practical examples** - Real-world use cases and problem solving
- **📊 Multiple output formats** - Human-readable and JSON structured output
- **⚡ Efficient algorithms** - Implementation of classical mathematical algorithms

---

## 🌟 **Quick Examples**

```bash
# Find GCD of two numbers
modarithm gcd --numbers "48,18"
# Output: 6

# Generate multiples with JSON output
modarithm multiples --n 7 --limit 3 --json
# Output: {"all": [-21, -14, -7, 0, 7, 14, 21], ...}

# Fast modular exponentiation
modarithm modexp --base 3 --exponent 4 --modulus 5
# Output: 1

# Find modular inverse
modarithm inverse --number 3 --modulus 7
# Output: 5
```

---

## 🤝 **Contributing**

Interested in contributing? Check out our **[Development Guide](Dev-Guide)** for:
- Project structure overview
- How to set up development environment
- Testing procedures and guidelines
- Contribution workflow

---

## 📄 **License**

This project is licensed under the MIT License. See the main repository for full license details.

---

## 🔗 **External Links**

- **[GitHub Repository](https://github.com/cristianino/modarithm-cli)** - Source code and releases
- **[Latest Release](https://github.com/cristianino/modarithm-cli/releases/latest)** - Download pre-built binaries
- **[Report Issues](https://github.com/cristianino/modarithm-cli/issues)** - Bug reports and feature requests

---

<div align="center">

**⭐ If you find this tool useful, please give it a star on GitHub! ⭐**

*Happy exploring modular arithmetic!* 🚀

</div>
<- Resolves workflow deprecation Last updated: sáb 06 sep 2025 16:42:53 -05 -->
