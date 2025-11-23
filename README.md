# OSQR: OpenSecureQR

<div align="center">


**A Modern, Cryptographically-Verified QR Payment Payload Standard**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Version](https://img.shields.io/badge/version-1.0-blue.svg)](https://github.com/bestsocialdiary/opensecureqr)
[![Status](https://img.shields.io/badge/status-draft-orange.svg)](https://github.com/bestsocialdiary/opensecureqr)

[Whitepaper](#whitepaper) • [Features](#features) • [Quick Start](#quick-start) • [Documentation](#documentation) • [Contributing](#contributing)

</div>

---

## 📋 Table of Contents

- [About](#about)
- [Why OSQR?](#why-osqr)
- [Key Features](#key-features)
- [Technical Overview](#technical-overview)
- [Comparison with EMV QR](#comparison-with-emv-qr)
- [Quick Start](#quick-start)
- [Payload Structure](#payload-structure)
- [Security](#security)
- [Reference Implementations](#reference-implementations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## 🎯 About

OSQR (OpenSecureQR) is a **fully open-source, cryptographically-secured QR payment payload standard** designed to replace legacy QR formats with modern security guarantees. Unlike traditional QR payment systems (including EMVCo's EMV® QR), OSQR provides:

- ✅ **Cryptographic signatures** (Ed25519, ECDSA P-256)
- ✅ **Tamper detection** and payload integrity verification
- ✅ **Anti-replay mechanisms** with dynamic expiry windows
- ✅ **Merchant authentication** to prevent impersonation
- ✅ **Optional encryption** (XChaCha20-Poly1305)
- ✅ **Zero licensing fees** – completely open and royalty-free

---

## ❓ Why OSQR?

QR-based payment systems have become globally popular, but widely-used formats suffer from critical security weaknesses:

| Problem | Impact |
|---------|--------|
| **No signatures** | Anyone can edit merchant IDs or payment amounts |
| **Static QR vulnerability** | Malicious QR codes can physically replace legitimate ones |
| **Weak anti-replay** | Dynamic QR codes can be captured and replayed |
| **Merchant spoofing** | Fake merchant metadata misleads users |
| **Rigid structure** | TLV format is difficult to extend |
| **Licensing restrictions** | EMV QR requires certifications and fees |

OSQR solves these issues with modern cryptography and an open standard.

---

## ✨ Key Features

### 🔐 Security First
- **Ed25519 Digital Signatures** – Fast, secure, widely supported
- **SHA-256 Payload Hashing** – Ensures data integrity
- **Dynamic Expiry Windows** – Prevents replay attacks
- **Optional Payload Encryption** – Protects sensitive metadata

### 🌐 Open & Interoperable
- **Royalty-Free** – No licensing fees or certifications required
- **JSON-Based** – Human-readable and developer-friendly
- **Versioned** – Forward-compatible with future extensions
- **Multi-Language Support** – Reference implementations in JS, Python, Java, Go, Dart

### 🚀 Modern Architecture
- **Canonical JSON Encoding** – Consistent serialization
- **Base64url Encoding** – Compact QR representation
- **Extensible Metadata** – Support for custom fields and future features
- **Backward Compatible** – Can coexist with EMV QR during migration

---

## 🔧 Technical Overview

### OSQR Payload Format

```
OSQR1:<base64url_encoded_json>
```

### Core JSON Structure

```json
{
  "v": 1,
  "type": "dynamic",
  "merchant": {
    "id": "urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000",
    "name": "WEBYMIND CAFE",
    "country": "MU",
    "currency": "MUR"
  },
  "tx": {
    "id": "TX-2025-11-24-0001",
    "amount": 250.50,
    "timestamp": 1766563210,
    "expires_at": 1766563270
  },
  "meta": {
    "note": "Latte + croissant",
    "pos_id": "POS-1234",
    "channel": "in_store"
  },
  "sec": {
    "alg": "ED25519",
    "kid": "key-2025-01",
    "hash": "base64url(SHA256(core_fields))",
    "sig": "base64url(signature)"
  }
}
```

---

## 📊 Comparison with EMV QR

| Feature | EMV QR | OSQR |
|---------|--------|------|
| **Open and royalty-free** | ❌ No | ✅ Yes |
| **Cryptographic signatures** | ❌ No | ✅ Yes |
| **Dynamic QR anti-replay** | ⚠️ Weak | ✅ Strong |
| **Modern crypto** | ❌ None | ✅ Ed25519, XChaCha20 |
| **Extensibility** | ⚠️ Limited TLV | ✅ JSON, versioned |
| **Tamper-proof** | ❌ No | ✅ Yes |
| **Merchant authentication** | ⚠️ Weak | ✅ Strong |
| **Payload encryption** | ❌ No | ✅ Optional |
| **Developer friendliness** | ❌ Low | ✅ Very high |

---

## 🚀 Quick Start

### Installation

```bash
# JavaScript/TypeScript
npm install opensecureqr

# Python
pip install opensecureqr

# Go
go get github.com/bestsocialdiary/opensecureqr-go
```

### Generate a Dynamic OSQR (Merchant Side)

```javascript
import { OSQR } from 'opensecureqr';

const osqr = new OSQR();

const payload = osqr.generate({
  type: 'dynamic',
  merchant: {
    id: 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
    name: 'WEBYMIND CAFE',
    country: 'MU',
    currency: 'MUR'
  },
  transaction: {
    id: 'TX-2025-11-24-0001',
    amount: 250.50,
    expiresIn: 60 // seconds
  },
  metadata: {
    note: 'Latte + croissant'
  }
}, merchantPrivateKey);

console.log(payload); // OSQR1:eyJ2IjoxLCJ0eXBlI...
```

### Verify OSQR (Wallet/App Side)

```javascript
import { OSQR } from 'opensecureqr';

const osqr = new OSQR();

try {
  const verified = await osqr.verify(scannedQR, merchantPublicKey);
  
  console.log('Merchant:', verified.merchant.name);
  console.log('Amount:', verified.tx.amount, verified.merchant.currency);
  console.log('Note:', verified.meta.note);
  
  // Proceed with payment
} catch (error) {
  console.error('Invalid QR code:', error.message);
}
```

---

## 🔐 Security

### Threat Model

OSQR protects against:

- ✅ **QR Replacement Attacks** – Signature binds merchant identity
- ✅ **Replay Attacks** – Dynamic expiry + signed timestamps
- ✅ **Merchant Impersonation** – Public key verification
- ✅ **Data Tampering** – Hash + signature protect integrity
- ✅ **MITM Attacks** – Cryptographic verification prevents modification
- ✅ **Amount Spoofing** – Signed transaction details

### Verification Process

1. Verify `OSQR1:` prefix
2. Base64url decode → JSON parse
3. Check version and expiry
4. Fetch merchant public key
5. Canonicalize core fields
6. Compute SHA-256 hash
7. Verify Ed25519 signature
8. ✅ Display verified payment details

---

## 📦 Reference Implementations

| Language | Status | Repository |
|----------|--------|------------|
| JavaScript/TypeScript | 🚧 In Progress | [opensecureqr-js](https://github.com/bestsocialdiary/opensecureqr-js) |
| Python | 🚧 In Progress | [opensecureqr-py](https://github.com/bestsocialdiary/opensecureqr-py) |
| Java | 📝 Planned | [opensecureqr-java](https://github.com/bestsocialdiary/opensecureqr-java) |
| Go | 📝 Planned | [opensecureqr-go](https://github.com/bestsocialdiary/opensecureqr-go) |
| Dart/Flutter | 📝 Planned | [opensecureqr-dart](https://github.com/bestsocialdiary/opensecureqr-dart) |

All implementations are licensed under **Apache-2.0**.

---

## 🗺️ Roadmap

### Version 1.0 (Current)
- [x] Core specification
- [x] Ed25519 signatures
- [x] Dynamic QR with expiry
- [x] Static QR support
- [ ] Reference implementations

### Version 1.1 (Q2 2025)
- [ ] Encrypted metadata (XChaCha20-Poly1305)
- [ ] POS geolocation verification
- [ ] Offline voucher support
- [ ] Multi-language SDK documentation

### Version 2.0 (Q4 2025)
- [ ] DID-based merchant IDs
- [ ] Zero-knowledge proofs for metadata
- [ ] Blockchain-anchored merchant registry (optional)
- [ ] Multi-signature merchant authentication

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

1. **Report Issues** – Found a bug or security concern? [Open an issue](https://github.com/bestsocialdiary/opensecureqr/issues)
2. **Submit PRs** – Improvements to spec, implementations, or docs
3. **Join Discussions** – Share ideas in [GitHub Discussions](https://github.com/bestsocialdiary/opensecureqr/discussions)
4. **Spread the Word** – Star ⭐ this repo and share OSQR

### Development Setup

```bash
git clone https://github.com/bestsocialdiary/opensecureqr.git
cd opensecureqr
npm install
npm test
```

Please read our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📄 License

- **Specification**: [Creative Commons CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Reference Implementations**: [Apache-2.0](LICENSE)

This means:
- ✅ Free to use, modify, and distribute
- ✅ Commercial use allowed
- ✅ No licensing fees or royalties
- ✅ Attribution required

---

## 👤 Author

**Abu Bokor Siddick**

---

## 🌟 Acknowledgments

Special thanks to:
- The open-source cryptography community
- Contributors to Ed25519, NaCl, and libsodium
- Payment system innovators worldwide

---


---

<div align="center">

**OSQR is not merely a format. It is a community-driven initiative to evolve QR payments into a transparent, secure, and open ecosystem.**

Made with ❤️ by the OSQR Community

[⭐ Star this repo](https://github.com/bestsocialdiary/opensecureqr) if you find it useful!

</div>