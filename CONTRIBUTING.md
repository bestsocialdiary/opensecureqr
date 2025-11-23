# Contributing to OSQR

Thank you for your interest in contributing to OpenSecureQR (OSQR)! We welcome contributions from the community to help make QR payments more secure and accessible worldwide.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [How Can I Contribute?](#how-can-i-contribute)
3. [Getting Started](#getting-started)
4. [Development Process](#development-process)
5. [Pull Request Process](#pull-request-process)
6. [Coding Standards](#coding-standards)
7. [Testing Guidelines](#testing-guidelines)
8. [Documentation](#documentation)
9. [Community](#community)

---

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.

---

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce** the issue
- **Expected behavior**
- **Actual behavior**
- **Environment details** (OS, language version, library versions)
- **Code samples** or test cases demonstrating the bug

**Security vulnerabilities** should be reported privately to security@bestsocialdiary.com (see [SECURITY.md](SECURITY.md)).

### Suggesting Enhancements

Enhancement suggestions are welcome! Please provide:

- **Clear use case** explaining why this enhancement is needed
- **Detailed description** of the proposed functionality
- **Examples** of how it would be used
- **Potential drawbacks** or concerns
- **Alternatives considered**

### Contributing Code

We welcome code contributions in several areas:

1. **Reference Implementations**
   - JavaScript/TypeScript
   - Python
   - Java
   - Go
   - Dart/Flutter
   - Other languages

2. **Specification Improvements**
   - Clarifications
   - Edge case handling
   - Security enhancements
   - New features

3. **Documentation**
   - Tutorials
   - Examples
   - API documentation
   - Translations

4. **Testing**
   - Test vectors
   - Unit tests
   - Integration tests
   - Security tests

5. **Tooling**
   - CLI tools
   - Browser extensions
   - Mobile apps
   - Developer tools

---

## Getting Started

### 1. Fork the Repository

Click the "Fork" button on GitHub to create your own copy.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/opensecureqr.git
cd opensecureqr
```

### 3. Add Upstream Remote

```bash
git remote add upstream https://github.com/bestsocialdiary/opensecureqr.git
```

### 4. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

Branch naming conventions:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `test/` - Test additions/improvements
- `refactor/` - Code refactoring

### 5. Set Up Development Environment

**JavaScript/TypeScript**:
```bash
npm install
npm test
```

**Python**:
```bash
pip install -r requirements-dev.txt
pytest
```

**Go**:
```bash
go mod download
go test ./...
```

---

## Development Process

### 1. Make Your Changes

- Write clean, readable code
- Follow language-specific conventions
- Add tests for new functionality
- Update documentation as needed

### 2. Test Your Changes

```bash
# Run all tests
npm test        # JavaScript
pytest          # Python
go test ./...   # Go
mvn test        # Java

# Run specific tests
npm test -- --grep "signature"
pytest tests/test_signature.py
```

### 3. Commit Your Changes

Write clear, descriptive commit messages:

```bash
git add .
git commit -m "feat: add support for ECDSA P-256 signatures

- Implement ECDSA P-256 signing and verification
- Add test vectors for ECDSA
- Update documentation with ECDSA examples

Closes #123"
```

**Commit Message Format**:
```
<type>: <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Test additions/changes
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `chore`: Maintenance tasks

### 4. Keep Your Branch Updated

```bash
git fetch upstream
git rebase upstream/main
```

### 5. Push to Your Fork

```bash
git push origin feature/your-feature-name
```

---

## Pull Request Process

### 1. Create a Pull Request

Go to your fork on GitHub and click "New Pull Request".

### 2. Fill Out PR Template

Provide:
- **Description** of changes
- **Motivation** and context
- **How has this been tested?**
- **Types of changes**: Bug fix, new feature, breaking change
- **Checklist**: Tests, documentation, code style

### 3. PR Title Format

```
<type>(<scope>): <subject>

Examples:
feat(js): add XChaCha20-Poly1305 encryption support
fix(spec): clarify canonical JSON serialization rules
docs(guide): add Go implementation examples
test(vectors): add test vectors for static QR
```

### 4. Code Review

- Address review comments promptly
- Be open to feedback and suggestions
- Make requested changes and push to your branch
- PR will auto-update with new commits

### 5. Merging

Once approved:
- Maintainers will merge your PR
- Your branch can be deleted
- Changes will be included in next release

---

## Coding Standards

### General Principles

1. **Clarity over cleverness** - Write code that's easy to understand
2. **Security first** - Consider security implications of all changes
3. **Compatibility** - Maintain backward compatibility when possible
4. **Performance** - Consider performance, but prioritize correctness
5. **Testing** - All code should be testable and tested

### JavaScript/TypeScript

```javascript
// Use ESLint configuration
// Follow Airbnb JavaScript Style Guide

// Good
function generateOSQR(merchantInfo, txInfo) {
  validateMerchantInfo(merchantInfo);
  validateTransactionInfo(txInfo);

  const payload = buildPayload(merchantInfo, txInfo);
  const signature = signPayload(payload);

  return encodeOSQR(payload, signature);
}

// Bad
function gen(m,t){return enc(build(m,t),sign(build(m,t)));}
```

**TypeScript**:
- Use strict mode
- Define interfaces for all data structures
- Avoid `any` type

### Python

```python
# Follow PEP 8
# Use Black for formatting
# Use type hints

# Good
def generate_osqr(
    merchant_info: MerchantInfo,
    tx_info: TransactionInfo,
    metadata: Optional[Dict[str, Any]] = None
) -> str:
    """Generate OSQR string.

    Args:
        merchant_info: Merchant information
        tx_info: Transaction details
        metadata: Optional metadata

    Returns:
        OSQR string

    Raises:
        ValueError: If validation fails
    """
    validate_merchant_info(merchant_info)
    validate_transaction_info(tx_info)

    payload = build_payload(merchant_info, tx_info, metadata)
    signature = sign_payload(payload)

    return encode_osqr(payload, signature)
```

### Go

```go
// Follow Effective Go guidelines
// Use gofmt for formatting
// Use golint for linting

// Good
func GenerateOSQR(merchantInfo MerchantInfo, txInfo TransactionInfo) (string, error) {
    if err := validateMerchantInfo(merchantInfo); err != nil {
        return "", fmt.Errorf("invalid merchant info: %w", err)
    }

    if err := validateTransactionInfo(txInfo); err != nil {
        return "", fmt.Errorf("invalid transaction info: %w", err)
    }

    payload := buildPayload(merchantInfo, txInfo)
    signature, err := signPayload(payload)
    if err != nil {
        return "", fmt.Errorf("signing failed: %w", err)
    }

    return encodeOSQR(payload, signature), nil
}
```

### Java

```java
// Follow Google Java Style Guide
// Use Checkstyle for linting

public class OSQRGenerator {
    /**
     * Generate OSQR string.
     *
     * @param merchantInfo Merchant information
     * @param txInfo Transaction details
     * @return OSQR string
     * @throws ValidationException if validation fails
     * @throws SignatureException if signing fails
     */
    public String generateOSQR(
            MerchantInfo merchantInfo,
            TransactionInfo txInfo)
            throws ValidationException, SignatureException {

        validateMerchantInfo(merchantInfo);
        validateTransactionInfo(txInfo);

        Payload payload = buildPayload(merchantInfo, txInfo);
        byte[] signature = signPayload(payload);

        return encodeOSQR(payload, signature);
    }
}
```

---

## Testing Guidelines

### Test Coverage

Aim for:
- **Unit tests**: 80%+ coverage
- **Integration tests**: Critical flows
- **Security tests**: All attack scenarios

### Writing Tests

**Test Structure**:
```javascript
describe('OSQR Generation', () => {
  describe('Dynamic QR', () => {
    it('should generate valid OSQR string', () => {
      // Arrange
      const merchantInfo = createMerchantInfo();
      const txInfo = createTransactionInfo();

      // Act
      const osqr = generator.generateDynamic(merchantInfo, txInfo);

      // Assert
      expect(osqr).toMatch(/^OSQR1:/);
      expect(osqr.length).toBeGreaterThan(100);
    });

    it('should include correct expiry timestamp', () => {
      const osqr = generator.generateDynamic(merchantInfo, {
        ...txInfo,
        expiresIn: 120
      });

      const payload = parseOSQR(osqr);
      expect(payload.tx.expires_at - payload.tx.timestamp).toBe(120);
    });

    it('should reject negative amounts', () => {
      expect(() => {
        generator.generateDynamic(merchantInfo, {
          ...txInfo,
          amount: -100
        });
      }).toThrow('INVALID_AMOUNT');
    });
  });
});
```

### Test Naming

- Describe **what** is being tested
- Describe **expected behavior**
- Use "should" statements

```javascript
// Good
it('should reject expired QR codes')
it('should verify signature with correct public key')
it('should throw error for invalid country code')

// Bad
it('test1')
it('works')
it('checks signature')
```

### Test Vectors

Add official test vectors for:
- Valid payloads (static and dynamic)
- Invalid payloads
- Edge cases
- Attack scenarios

---

## Documentation

### Code Documentation

**JavaScript (JSDoc)**:
```javascript
/**
 * Generate OSQR string for dynamic QR code.
 *
 * @param {MerchantInfo} merchantInfo - Merchant details
 * @param {TransactionInfo} txInfo - Transaction details
 * @param {Object} [metadata={}] - Optional metadata
 * @returns {string} OSQR string
 * @throws {ValidationError} If validation fails
 * @throws {SignatureError} If signing fails
 *
 * @example
 * const osqr = generator.generateDynamic(
 *   { id: '...', name: 'Cafe', country: 'US', currency: 'USD' },
 *   { id: 'TX-123', amount: 10.50, expiresIn: 60 }
 * );
 */
function generateDynamic(merchantInfo, txInfo, metadata = {}) {
  // ...
}
```

**Python (Docstrings)**:
```python
def generate_dynamic(
    merchant_info: MerchantInfo,
    tx_info: TransactionInfo,
    metadata: Optional[Dict[str, Any]] = None
) -> str:
    """Generate OSQR string for dynamic QR code.

    Args:
        merchant_info: Merchant details (id, name, country, currency)
        tx_info: Transaction details (id, amount, expiresIn)
        metadata: Optional metadata (note, pos_id, etc.)

    Returns:
        OSQR string starting with "OSQR1:"

    Raises:
        ValidationError: If validation fails
        SignatureError: If signing fails

    Example:
        >>> osqr = generator.generate_dynamic(
        ...     merchant_info={'id': '...', 'name': 'Cafe', ...},
        ...     tx_info={'id': 'TX-123', 'amount': 10.50, ...}
        ... )
        >>> print(osqr)
        OSQR1:eyJ2IjoxLC...
    """
```

### README and Guides

- Keep examples simple and practical
- Provide context and explanations
- Include common pitfalls and solutions
- Add links to relevant specifications

### Changelog

Update [CHANGELOG.md](CHANGELOG.md) with:
- New features
- Bug fixes
- Breaking changes
- Deprecations

Format:
```markdown
## [Unreleased]

### Added
- Support for ECDSA P-256 signatures

### Fixed
- Canonical JSON serialization for nested objects

### Changed
- Updated test vectors with new examples

### Deprecated
- None

### Removed
- None

### Security
- Fixed timing attack in hash comparison
```

---

## Community

### Communication Channels

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: Questions, ideas, general discussion
- **Email**: security@bestsocialdiary.com (security issues only)

### Getting Help

- Check [documentation](https://github.com/bestsocialdiary/opensecureqr/tree/main/docs)
- Search [existing issues](https://github.com/bestsocialdiary/opensecureqr/issues)
- Ask in [Discussions](https://github.com/bestsocialdiary/opensecureqr/discussions)

### Providing Help

- Answer questions in Discussions
- Review pull requests
- Improve documentation
- Share your use cases and implementations

---

## Recognition

Contributors are recognized in:
- [Contributors list](https://github.com/bestsocialdiary/opensecureqr/graphs/contributors)
- Release notes for significant contributions
- README acknowledgments for major features

---

## License

By contributing, you agree that your contributions will be licensed under:
- **Specification**: Creative Commons CC BY 4.0
- **Code**: Apache License 2.0

See [LICENSE](LICENSE) for details.

---

## Questions?

If you have questions about contributing, please:
1. Check this guide and other documentation
2. Search existing issues and discussions
3. Open a new discussion

Thank you for contributing to OSQR! 🎉

---

**Last Updated**: November 2024
