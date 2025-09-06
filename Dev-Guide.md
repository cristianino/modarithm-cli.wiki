# Development Guide

Welcome to the Modarithm CLI development guide! This document provides comprehensive information for contributors, including project structure, setup instructions, and development workflows.

## 🏗️ Project Structure

```
modarithm-cli/
├── main.go                 # Entry point
├── go.mod                  # Go module dependencies
├── go.sum                  # Go module checksums
├── Makefile               # Build automation
├── build.sh               # Build script
├── release.sh             # Release automation
├── LICENSE                # MIT License
├── README.md              # Main documentation
├── MATH_FORMULAS.md       # Mathematical implementation details
├── CONTRIBUTING.md        # Contribution guidelines
├── RELEASE_NOTES.md       # Version history
├── RELEASE.md             # Release process
├── coverage.out           # Test coverage report
│
├── cmd/modarithm/         # Command implementations
│   ├── root.go            # Root command and CLI setup
│   ├── multiples.go       # Multiples command
│   ├── gcd.go             # GCD command
│   ├── lcm.go             # LCM command
│   ├── modexp.go          # Modular exponentiation
│   ├── inverse.go         # Modular inverse
│   └── congruence.go      # Congruence operations
│
├── internal/mathx/        # Core mathematical library
│   ├── gcd.go             # GCD implementation
│   ├── gcd_test.go        # GCD tests
│   ├── lcm.go             # LCM implementation
│   ├── lcm_test.go        # LCM tests
│   ├── modexp.go          # Modular exponentiation
│   ├── modexp_test.go     # Modular exp tests
│   ├── inverse.go         # Modular inverse
│   ├── inverse_test.go    # Inverse tests
│   ├── congruence.go      # Congruence operations
│   ├── congruence_test.go # Congruence tests
│   ├── multiples.go       # Multiples generation
│   └── multiples_test.go  # Multiples tests
│
├── pkg/formatx/           # Output formatting utilities
│   └── table.go           # Table formatting
│
├── testdata/              # Test data files
├── tests/                 # Integration tests
│   ├── run_tests.sh       # Test runner script
│   ├── integration/       # Integration test cases
│   ├── testdata/          # Test data for integration
│   └── unit/              # Unit test helpers
└── .github/               # GitHub workflows (if present)
```

---

## 🛠️ Development Setup

### Prerequisites

- **Go 1.22+** - [Install Go](https://golang.org/doc/install)
- **Git** - Version control
- **Make** - Build automation (optional but recommended)
- **A code editor** - VS Code, GoLand, Vim, etc.

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cristianino/modarithm-cli.git
   cd modarithm-cli
   ```

2. **Install dependencies:**
   ```bash
   go mod tidy
   ```

3. **Verify setup:**
   ```bash
   go run main.go --help
   ```

4. **Run tests:**
   ```bash
   make test
   # or
   go test ./...
   ```

5. **Build the project:**
   ```bash
   make build
   # or
   go build -o modarithm main.go
   ```

---

## 🧪 Testing

### Test Structure

- **Unit tests:** Located alongside source files (`*_test.go`)
- **Integration tests:** In `tests/integration/`
- **Test data:** In `testdata/` and `tests/testdata/`

### Running Tests

```bash
# Run all tests
make test

# Run tests with coverage
make coverage

# Run specific package tests
go test ./internal/mathx/

# Run tests with verbose output
go test -v ./...

# Run integration tests
./tests/run_tests.sh

# Benchmark tests
go test -bench=. ./internal/mathx/
```

### Writing Tests

#### Unit Test Example
```go
// internal/mathx/gcd_test.go
func TestGCD(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"basic case", 48, 18, 6},
        {"coprime", 17, 19, 1},
        {"zero input", 0, 5, 5},
        {"negative numbers", -12, 8, 4},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := GCD(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("GCD(%d, %d) = %d; want %d", 
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

#### Benchmark Example
```go
func BenchmarkGCD(b *testing.B) {
    for i := 0; i < b.N; i++ {
        GCD(123456789, 987654321)
    }
}
```

### Test Coverage Goals

- **Minimum:** 90% coverage for all packages
- **Target:** 95%+ coverage for critical mathematical functions
- **Edge cases:** Comprehensive testing of boundary conditions

---

## 🔧 Build System

### Makefile Targets

```bash
# Build the application
make build

# Run tests
make test

# Generate test coverage report
make coverage

# Run linter
make lint

# Build for all platforms
make build-all

# Clean build artifacts
make clean

# Install locally
make install
```

### Build Scripts

#### build.sh
- Cross-platform compilation
- Binary optimization
- Checksum generation

#### release.sh
- Automated release process
- Version tagging
- Asset preparation

---

## 📝 Coding Standards

### Go Style Guidelines

Follow the official [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments) and these project-specific guidelines:

#### Naming Conventions
```go
// Good: descriptive function names
func CalculateGCD(a, b int) int { }
func GenerateMultiples(n, limit int) []int { }

// Good: meaningful variable names
euclideanAlgorithm := true
modularInverse := calculateInverse(a, m)

// Avoid: abbreviations and single letters (except for loops)
func GCD(a, b int) int { } // OK for well-known abbreviations
```

#### Error Handling
```go
// Always handle errors explicitly
result, err := someOperation()
if err != nil {
    return fmt.Errorf("operation failed: %w", err)
}

// Use meaningful error messages
if modulus == 0 {
    return 0, errors.New("modulus cannot be zero")
}
```

#### Documentation
```go
// Package documentation
// Package mathx provides core mathematical operations for modular arithmetic.
package mathx

// Function documentation with examples
// GCD calculates the greatest common divisor of two integers using
// the Euclidean algorithm.
//
// Example:
//   gcd := GCD(48, 18) // returns 6
func GCD(a, b int) int {
    // Implementation...
}
```

### Mathematical Accuracy

- **Always validate inputs** before mathematical operations
- **Handle edge cases** explicitly (zero, negative numbers, overflow)
- **Use appropriate algorithms** for different input ranges
- **Include mathematical references** in comments for complex algorithms

```go
// ValidateInputs ensures inputs are suitable for GCD calculation
func ValidateInputs(a, b int) error {
    // GCD is undefined for (0,0), but we handle it gracefully
    if a == 0 && b == 0 {
        return errors.New("GCD(0,0) is mathematically undefined")
    }
    return nil
}
```

---

## 🚀 Contributing Workflow

### 1. Issue Creation

Before starting work:
1. Check existing issues and discussions
2. Create a clear issue describing the problem/feature
3. Wait for maintainer feedback before starting implementation

### 2. Development Process

```bash
# 1. Create feature branch
git checkout -b feature/prime-factorization

# 2. Make changes following coding standards
# 3. Add tests for new functionality
# 4. Run tests and ensure they pass
make test

# 5. Run linter
make lint

# 6. Update documentation if needed
# 7. Commit with clear messages
git commit -m "feat: implement prime factorization algorithm"
```

### 3. Commit Message Format

Use semantic commit messages:

```
feat: add new feature
fix: bug fix
docs: documentation changes
test: adding or modifying tests
refactor: code refactoring
perf: performance improvements
chore: maintenance tasks
```

Examples:
```
feat: implement Chinese Remainder Theorem solver
fix: handle negative inputs in modular inverse calculation
docs: add examples for multiples command
test: improve coverage for edge cases in GCD
refactor: optimize memory usage in prime generation
perf: use binary exponentiation for large modular powers
chore: update dependencies to latest versions
```

### 4. Pull Request Guidelines

- **Clear title and description**
- **Reference related issues**
- **Include test results**
- **Update documentation**
- **Keep PRs focused and small**

---

## 🧮 Mathematical Implementation Guidelines

### Algorithm Selection

1. **Choose proven algorithms** with good complexity
2. **Cite mathematical sources** in comments
3. **Consider numerical stability** for large inputs
4. **Implement the most straightforward version first**

### Example: Implementing a New Mathematical Function

```go
// Package: internal/mathx/totient.go

// EulerTotient calculates Euler's totient function φ(n).
// The totient function counts the positive integers up to n 
// that are relatively prime to n.
//
// Mathematical formula: φ(n) = n * ∏(1 - 1/p) for all prime factors p of n
// Reference: Hardy & Wright, "An Introduction to the Theory of Numbers"
//
// Time complexity: O(√n) for factorization
// Space complexity: O(1)
func EulerTotient(n int) (int, error) {
    if n <= 0 {
        return 0, errors.New("totient function undefined for non-positive integers")
    }
    
    if n == 1 {
        return 1, nil
    }
    
    result := n
    
    // Handle factor 2
    if n%2 == 0 {
        result = result / 2
        for n%2 == 0 {
            n = n / 2
        }
    }
    
    // Handle odd factors
    for i := 3; i*i <= n; i += 2 {
        if n%i == 0 {
            result = result - result/i
            for n%i == 0 {
                n = n / i
            }
        }
    }
    
    // If n is still > 1, then it's a prime factor
    if n > 1 {
        result = result - result/n
    }
    
    return result, nil
}
```

### Testing Mathematical Functions

```go
func TestEulerTotient(t *testing.T) {
    tests := []struct {
        n        int
        expected int
        wantErr  bool
    }{
        {1, 1, false},          // φ(1) = 1
        {2, 1, false},          // φ(2) = 1
        {6, 2, false},          // φ(6) = φ(2×3) = 2
        {9, 6, false},          // φ(9) = φ(3²) = 9×(1-1/3) = 6
        {10, 4, false},         // φ(10) = φ(2×5) = 4
        {0, 0, true},           // Error case
        {-5, 0, true},          // Error case
    }

    for _, tt := range tests {
        t.Run(fmt.Sprintf("φ(%d)", tt.n), func(t *testing.T) {
            result, err := EulerTotient(tt.n)
            
            if tt.wantErr {
                if err == nil {
                    t.Errorf("EulerTotient(%d) expected error", tt.n)
                }
                return
            }
            
            if err != nil {
                t.Errorf("EulerTotient(%d) unexpected error: %v", tt.n, err)
                return
            }
            
            if result != tt.expected {
                t.Errorf("EulerTotient(%d) = %d; want %d", tt.n, result, tt.expected)
            }
        })
    }
}
```

---

## 📚 Documentation Standards

### Code Documentation

- **Package-level documentation** explaining purpose
- **Function documentation** with mathematical context
- **Complex algorithm explanations** with references
- **Example usage** in documentation

### Wiki Documentation

When adding new features, update the wiki:

1. **Command documentation** in `Commands/` directory
2. **Cookbook examples** for practical usage
3. **JSON output format** updates
4. **Mathematical explanations** with references

---

## 🔍 Debugging and Profiling

### Debugging Techniques

```bash
# Debug with delve
go install github.com/go-delve/delve/cmd/dlv@latest
dlv debug main.go -- gcd --numbers "48,18"

# Race condition detection
go test -race ./...

# Memory profiling
go test -memprofile=mem.prof -bench=.
go tool pprof mem.prof
```

### Performance Profiling

```bash
# CPU profiling
go test -cpuprofile=cpu.prof -bench=BenchmarkGCD
go tool pprof cpu.prof

# Trace analysis
go test -trace=trace.out -bench=.
go tool trace trace.out
```

---

## 🚀 Release Process

### Version Numbering

Follow [Semantic Versioning](https://semver.org/):
- **MAJOR.MINOR.PATCH** format
- **MAJOR:** Breaking changes
- **MINOR:** New features (backward compatible)
- **PATCH:** Bug fixes

### Release Checklist

1. **Update version** in relevant files
2. **Update RELEASE_NOTES.md**
3. **Run full test suite**
4. **Build and test all platforms**
5. **Create release tag**
6. **Generate release assets**
7. **Update documentation**

---

## 🤝 Getting Help

### Resources

- **[GitHub Issues](https://github.com/cristianino/modarithm-cli/issues)** - Bug reports and feature requests
- **[GitHub Discussions](https://github.com/cristianino/modarithm-cli/discussions)** - Community support
- **[Mathematical Documentation](https://github.com/cristianino/modarithm-cli/blob/main/MATH_FORMULAS.md)** - Algorithm details

### Communication Guidelines

- **Be respectful** and constructive
- **Provide context** and examples
- **Search existing issues** before creating new ones
- **Use clear, descriptive titles**

---

<div align="center">

**🎉 Thank you for contributing to Modarithm CLI! 🎉**

*Your contributions help make modular arithmetic accessible to everyone.*

</div>
