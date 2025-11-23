# Changelog

All notable changes to the OSQR project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned for v1.1 (Q2 2025)
- Encrypted metadata (XChaCha20-Poly1305)
- POS geolocation verification
- Offline voucher support
- Multi-language SDK documentation

### Planned for v2.0 (Q4 2025)
- DID-based merchant IDs
- Zero-knowledge proofs for metadata
- Blockchain-anchored merchant registry (optional)
- Multi-signature merchant authentication
- Post-quantum cryptography support

## [1.0.0] - 2024-11-23

### Added
- Initial OSQR specification (version 1)
- Ed25519 digital signature support
- SHA-256 payload hashing
- Dynamic QR with expiry timestamps
- Static QR support
- Comprehensive whitepaper
- Technical specification document
- Security analysis document
- Implementation guide with examples
- Contributing guidelines
- Code of conduct
- JSON-based payload format
- Base64url encoding
- Canonical JSON (RFC 8785) serialization
- Merchant URN-based identifiers
- Public key registry specification
- ISO 4217 currency codes
- ISO 3166-1 alpha-2 country codes
- Error code definitions
- Test vector specification

### Security
- Tamper-proof payload integrity
- Merchant authentication via public key verification
- Anti-replay mechanisms with signed timestamps
- Resistance to QR replacement attacks
- Protection against amount tampering
- MITM attack prevention

### Documentation
- README with quick start guide
- WHITEPAPER.md with full technical details
- SPECIFICATION.md with formal spec
- SECURITY.md with threat analysis
- IMPLEMENTATION_GUIDE.md with code examples
- CONTRIBUTING.md for contributors
- CODE_OF_CONDUCT.md for community guidelines

## [0.1.0] - 2024-11-01

### Added
- Initial project structure
- Basic concept documentation
- Preliminary security analysis
- Comparison with EMV QR

---

## Version History

- **1.0.0** (2024-11-23): Initial public release
- **0.1.0** (2024-11-01): Internal draft

---

## Upgrade Guide

### From 0.x to 1.0

Version 1.0 is the first stable release. No upgrade path needed.

---

## Breaking Changes

None yet. This is the first stable release.

---

## Deprecation Notices

None.

---

**Note**: Dates in this changelog follow ISO 8601 format (YYYY-MM-DD).

For more details on each release, see the [GitHub Releases](https://github.com/bestsocialdiary/opensecureqr/releases) page.
