# Roadmap - Future Development

This roadmap outlines the planned features and development direction for Modarithm CLI. Our goal is to build a comprehensive tool for exploring modular arithmetic and its applications in cryptography.

## 🎯 Vision Statement

Transform Modarithm CLI from a basic modular arithmetic toolkit into a comprehensive educational and practical platform that bridges fundamental number theory with real-world cryptographic applications.

---

## 🚀 Development Stages

### ✅ Stage 1 – Fundamentals (COMPLETED)

**Status:** 🟢 **Released in v1.0.0**

Core modular arithmetic operations providing the foundation for more advanced features.

#### Implemented Features:
- **✅ Multiples & divisibility** - Generate multiples with flexible grouping
- **✅ Greatest Common Divisor (GCD)** - Euclidean algorithm implementation
- **✅ Least Common Multiple (LCM)** - Efficient calculation using GCD relationship
- **✅ Modular exponentiation** - Fast binary exponentiation algorithm
- **✅ Modular inverses** - Extended Euclidean algorithm
- **✅ Congruence relations** - Check and solve linear congruences

#### Key Achievements:
- Cross-platform binary distribution
- JSON output support for scripting integration
- Comprehensive test coverage
- Mathematical accuracy and edge case handling
- Performance optimization for large numbers

---

### 🔄 Stage 2 – Enhanced Mathematical Operations (IN PROGRESS)

**Status:** 🟡 **Target: v1.1.0 - Q1 2026**

Expand mathematical capabilities with more advanced number theory concepts.

#### Planned Features:

##### Prime Number Operations
- **Prime factorization** - Factor integers into prime components
  ```bash
  modarithm factor --number 84
  # Output: 84 = 2² × 3 × 7
  ```
- **Primality testing** - Efficient algorithms for large numbers
  ```bash
  modarithm prime --number 97 --algorithm miller-rabin
  # Output: 97 is prime (probability: 99.99%)
  ```
- **Prime generation** - Generate primes in ranges
  ```bash
  modarithm primes --range 100,200 --count 10
  # Output: [101, 103, 107, 109, 113, 127, 131, 137, 139, 149]
  ```

##### Extended Euclidean Algorithm
- **Bezout coefficients** - Find x, y such that ax + by = gcd(a,b)
  ```bash
  modarithm extended-gcd --a 35 --b 15
  # Output: gcd=5, x=1, y=-2 (35×1 + 15×(-2) = 5)
  ```

##### Advanced Modular Operations
- **Modular addition/subtraction/multiplication** - Comprehensive modular arithmetic
- **Quadratic residues** - Test if numbers are quadratic residues
- **Legendre and Jacobi symbols** - Number theory symbols

#### Development Timeline:
- **Q4 2025:** Prime factorization and basic primality testing
- **Q1 2026:** Extended Euclidean algorithm implementation
- **Q2 2026:** Advanced modular operations and testing
- **Q3 2026:** v1.1.0 release with comprehensive documentation

---

### 🔮 Stage 3 – Cryptographic Bridges (PLANNED)

**Status:** 🔵 **Target: v1.2.0 - Q4 2026**

Introduce concepts directly applicable to cryptographic systems.

#### Planned Features:

##### Number Theory Functions
- **Euler's totient function φ(n)** - Count integers coprime to n
  ```bash
  modarithm totient --number 12
  # Output: φ(12) = 4 (numbers: 1, 5, 7, 11)
  ```
- **Carmichael function λ(n)** - Least common multiple of orders
- **Order of elements** - Find multiplicative order in modular groups

##### Theorem Applications
- **Fermat's Little Theorem** - Demonstrate and apply
  ```bash
  modarithm fermat --base 3 --prime 7
  # Output: 3^(7-1) ≡ 1 (mod 7) ✓ (Fermat's Little Theorem verified)
  ```
- **Chinese Remainder Theorem** - Solve systems of congruences
  ```bash
  modarithm crt --system "x≡2(mod3),x≡1(mod5),x≡3(mod7)"
  # Output: x ≡ 52 (mod 105)
  ```
- **Wilson's Theorem** - Test and demonstrate

##### Primality and Factorization
- **Advanced primality tests** - Miller-Rabin, Solovay-Strassen
- **Pollard's rho algorithm** - Efficient factorization for large numbers
- **Trial division optimization** - Wheel factorization techniques

#### Educational Components:
- Interactive theorem demonstrations
- Step-by-step algorithm explanations
- Cryptographic relevance notes for each operation
- Performance comparisons between algorithms

---

### 🔒 Stage 4 – Cryptography Applications (FUTURE)

**Status:** 🔵 **Target: v2.0.0 - Q2 2027**

Implement actual cryptographic building blocks and simple cryptosystems.

#### Planned Features:

##### Key Generation Building Blocks
- **RSA key component generation** - p, q selection and validation
- **Safe prime generation** - Primes p where (p-1)/2 is also prime
- **Random number validation** - Cryptographically secure randomness testing

##### Simple Cryptosystems
- **Affine cipher** - Linear congruence-based encryption
  ```bash
  modarithm affine encrypt --text "HELLO" --a 3 --b 7
  modarithm affine decrypt --cipher "YBCCF" --a 3 --b 7
  ```
- **Hill cipher** - Matrix-based encryption using modular arithmetic
- **ElGamal components** - Discrete logarithm-based operations

##### Discrete Mathematics
- **Discrete logarithm problem** - Computing logarithms in finite groups
- **Baby-step giant-step algorithm** - Efficient discrete log computation
- **Pohlig-Hellman algorithm** - Specialized discrete log methods

##### Security Analysis
- **Attack simulation** - Demonstrate common cryptographic attacks
- **Parameter validation** - Security parameter checking for crypto schemes
- **Entropy analysis** - Randomness quality assessment

---

## 🤝 Community Involvement

### How to Contribute to the Roadmap

1. **Feature Requests** - Submit ideas via GitHub issues
2. **Algorithm Implementation** - Contribute mathematical algorithms
3. **Documentation** - Help improve explanations and examples
4. **Testing** - Validate mathematical correctness and performance
5. **Educational Content** - Create tutorials and learning materials

### Areas Seeking Contributions

- **Mathematical expertise** - Number theorists and cryptographers
- **Performance optimization** - Algorithm efficiency improvements
- **Educational design** - Learning experience enhancement
- **Cross-platform testing** - Ensure compatibility across systems
- **Documentation translation** - Multi-language support

---

## 📊 Success Metrics

### Quantitative Goals
- **Performance:** Handle 1024-bit numbers efficiently (< 1 second for basic operations)
- **Coverage:** Implement 95% of fundamental modular arithmetic operations
- **Quality:** Maintain 100% test coverage for mathematical correctness
- **Adoption:** Reach 1000+ GitHub stars and 500+ downloads per month

### Qualitative Goals
- **Educational value:** Positive feedback from students and educators
- **Mathematical accuracy:** Zero tolerance for computational errors
- **Usability:** Intuitive command-line interface design
- **Documentation quality:** Clear explanations accessible to beginners

---

## 🔗 Related Resources

- **[GitHub Issues](https://github.com/cristianino/modarithm-cli/issues)** - Feature requests and bug reports
- **[Development Guide](Dev-Guide)** - Contributing guidelines and setup
- **[Mathematical Documentation](https://github.com/cristianino/modarithm-cli/blob/main/MATH_FORMULAS.md)** - Algorithm implementations

---

<div align="center">

**🚀 Join us in building the future of modular arithmetic education and cryptographic exploration! 🚀**

*Your contributions and feedback help shape the direction of Modarithm CLI.*

</div>
