# OSQR Technical Specification

**Version**: 1.0
**Status**: Draft
**Last Updated**: November 2024

---

## Document Purpose

This document provides the formal technical specification for OpenSecureQR (OSQR) version 1.0. It serves as the normative reference for implementers of OSQR generators and validators.

---

## Table of Contents

1. [Terminology](#1-terminology)
2. [Format Specification](#2-format-specification)
3. [Field Definitions](#3-field-definitions)
4. [Validation Rules](#4-validation-rules)
5. [Cryptographic Specification](#5-cryptographic-specification)
6. [Encoding Rules](#6-encoding-rules)
7. [Error Codes](#7-error-codes)
8. [Conformance Requirements](#8-conformance-requirements)

---

## 1. Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### 1.1 Definitions

- **OSQR Payload**: The complete JSON object containing merchant, transaction, and security data
- **Core Fields**: The subset of fields included in signature computation (`v`, `type`, `merchant`, `tx`)
- **Canonical Form**: JSON serialization following RFC 8785
- **Signature**: Ed25519 or ECDSA digital signature over the hash of canonical core fields
- **Dynamic QR**: Time-limited payload with expiration
- **Static QR**: Persistent payload without expiration
- **Merchant**: Entity receiving payment
- **Wallet**: Application scanning and verifying OSQR
- **Registry**: Public key infrastructure storing merchant public keys

---

## 2. Format Specification

### 2.1 OSQR String Format

```
OSQR<VERSION>:<ENCODED_PAYLOAD>
```

**Components**:

| Component | Format | Example | Required |
|-----------|--------|---------|----------|
| Prefix | Literal `OSQR` | `OSQR` | YES |
| Version | Single digit `[0-9]` | `1` | YES |
| Separator | Literal `:` | `:` | YES |
| Encoded Payload | Base64url string | `eyJ2IjoxL...` | YES |

**Constraints**:
- Total length: 100-2000 characters (typical)
- MUST start with `OSQR`
- Version MUST be exactly one ASCII digit
- Separator MUST be colon (`:`)
- Encoded payload MUST be valid Base64url (RFC 4648 Section 5)

**Example**:
```
OSQR1:eyJ2IjoxLCJ0eXBlIjoiZHluYW1pYyIsIm1lcmNoYW50Ijp7ImlkIjoidXJuOm9zcXI6bWVyY2hhbnQ6dXVpZDo1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJuYW1lIjoiV0VCWU1JTkQgQ0FGRSIsImNvdW50cnkiOiJNVSIsImN1cnJlbmN5IjoiTVVSIn0sInR4Ijp7ImlkIjoiVFgtMjAyNS0xMS0yNC0wMDAxIiwiYW1vdW50IjoyNTAuNSwidGltZXN0YW1wIjoxNzY2NTYzMjEwLCJleHBpcmVzX2F0IjoxNzY2NTYzMjcwfSwic2VjIjp7ImFsZyI6IkVEMjU1MTkiLCJraWQiOiJrZXktMjAyNS0wMSIsImhhc2giOiJwTWoxNXRFck9wLU9iRjFMT2k4ZURaeUxlbTllVFR3ckdnLVo2TmQ4YTA4Iiwic2lnIjoiNVZaREFNTmdySEtRaHVMTWdHNkNpb2g0Zng2NDdWbDAySFBnWlNKSkFWVmZ1SUlWa0tNN3JNWWVPWEFjLWJScjBsdjE4RmxidmkifX0
```

### 2.2 Decoded Payload Structure

After Base64url decoding, the payload MUST be valid UTF-8 encoded JSON conforming to RFC 8259.

**Root Object**:
```json
{
  "v": <integer>,
  "type": <string>,
  "merchant": <object>,
  "tx": <object>,
  "meta": <object> (optional),
  "sec": <object>
}
```

---

## 3. Field Definitions

### 3.1 Version (`v`)

- **Type**: Integer
- **Required**: YES
- **Value**: `1`
- **Description**: OSQR specification version
- **Validation**: MUST equal `1` for this specification

### 3.2 Type (`type`)

- **Type**: String
- **Required**: YES
- **Allowed Values**: `"static"` | `"dynamic"`
- **Description**: Determines payload validity semantics
  - `"static"`: Persistent QR code, no expiration
  - `"dynamic"`: Time-limited QR code with expiration

### 3.3 Merchant Object

**Structure**:
```json
{
  "id": <string>,
  "name": <string>,
  "country": <string>,
  "currency": <string>,
  "category": <string> (optional),
  "contact": <object> (optional)
}
```

#### 3.3.1 Merchant ID (`merchant.id`)

- **Type**: String
- **Required**: YES
- **Format**: URN scheme `urn:osqr:merchant:<type>:<identifier>`
- **Max Length**: 100 characters
- **Allowed Types**:
  - `uuid`: UUID v4 identifier
  - `tax`: Tax/business registration number
  - `did`: Decentralized Identifier (future)

**Examples**:
```
urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000
urn:osqr:merchant:tax:us:12-3456789
urn:osqr:merchant:did:example:123456
```

**Validation**:
- MUST start with `urn:osqr:merchant:`
- MUST contain valid type and identifier
- MUST be unique per merchant

#### 3.3.2 Merchant Name (`merchant.name`)

- **Type**: String
- **Required**: YES
- **Max Length**: 50 characters
- **Character Set**: UTF-8
- **Description**: Human-readable merchant display name
- **Validation**: MUST NOT be empty

#### 3.3.3 Country (`merchant.country`)

- **Type**: String
- **Required**: YES
- **Format**: ISO 3166-1 alpha-2 code
- **Length**: Exactly 2 characters
- **Case**: UPPERCASE
- **Examples**: `US`, `GB`, `IN`, `MU`, `BR`

#### 3.3.4 Currency (`merchant.currency`)

- **Type**: String
- **Required**: YES
- **Format**: ISO 4217 code
- **Length**: Exactly 3 characters
- **Case**: UPPERCASE
- **Examples**: `USD`, `EUR`, `GBP`, `INR`, `MUR`

#### 3.3.5 Category (`merchant.category`)

- **Type**: String
- **Required**: NO
- **Format**: ISO 18245 Merchant Category Code (MCC)
- **Length**: 4 digits
- **Examples**: `5812` (eating places), `5411` (grocery stores)

#### 3.3.6 Contact (`merchant.contact`)

- **Type**: Object
- **Required**: NO
- **Fields**:
  - `phone`: String, E.164 format (e.g., `+14155552671`)
  - `email`: String, valid email address
  - `url`: String, valid HTTPS URL

### 3.4 Transaction Object (`tx`)

**Dynamic QR Structure**:
```json
{
  "id": <string>,
  "amount": <number>,
  "timestamp": <integer>,
  "expires_at": <integer>,
  "tip_enabled": <boolean> (optional),
  "partial_payment": <boolean> (optional)
}
```

**Static QR Structure**:
```json
{
  "id": <string> (optional),
  "amount": <number>,
  "amount_editable": <boolean>,
  "min_amount": <number> (optional),
  "max_amount": <number> (optional)
}
```

#### 3.4.1 Transaction ID (`tx.id`)

- **Type**: String
- **Required**: YES for dynamic, OPTIONAL for static
- **Max Length**: 50 characters
- **Format**: Alphanumeric + `-` and `_`
- **Description**: Unique transaction identifier
- **Validation**: MUST be unique per merchant per transaction

#### 3.4.2 Amount (`tx.amount`)

- **Type**: Number
- **Required**: YES
- **Range**: `>= 0`
- **Precision**: Maximum 2 decimal places
- **Description**: Transaction amount in specified currency
- **Special Values**:
  - `0`: User must enter amount (static QR)
  - `> 0`: Fixed amount (dynamic QR) or suggested amount (static QR)

#### 3.4.3 Timestamp (`tx.timestamp`)

- **Type**: Integer
- **Required**: YES for dynamic, NOT ALLOWED for static
- **Format**: Unix epoch (seconds since 1970-01-01T00:00:00Z)
- **Description**: Payload generation time
- **Validation**:
  - MUST be <= current time (with 60 second clock skew tolerance)
  - MUST be < `expires_at`

#### 3.4.4 Expiration (`tx.expires_at`)

- **Type**: Integer
- **Required**: YES for dynamic, NOT ALLOWED for static
- **Format**: Unix epoch (seconds since 1970-01-01T00:00:00Z)
- **Description**: Payload expiration time
- **Validation**:
  - MUST be > `timestamp`
  - MUST be <= `timestamp + 600` (max 10 minute window)
  - SHOULD be `timestamp + 60` for in-store (60 seconds)

#### 3.4.5 Amount Editable (`tx.amount_editable`)

- **Type**: Boolean
- **Required**: OPTIONAL (default `false`)
- **Use**: Static QR only
- **Description**: Whether user can modify amount

#### 3.4.6 Amount Limits (`tx.min_amount`, `tx.max_amount`)

- **Type**: Number
- **Required**: NO
- **Use**: Static QR with `amount_editable: true`
- **Validation**:
  - `min_amount` MUST be > 0
  - `max_amount` MUST be >= `min_amount`

### 3.5 Metadata Object (`meta`)

- **Type**: Object
- **Required**: NO
- **Description**: Optional application-specific metadata
- **Common Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `note` | String | Human-readable description |
| `pos_id` | String | Point-of-sale terminal identifier |
| `channel` | String | `in_store`, `online`, `mobile` |
| `location` | Object | GPS coordinates `{lat, lon, accuracy}` |
| `items` | Array | Line items `[{name, quantity, price}]` |
| `encrypted` | String | Encrypted metadata (base64url) |

**Extensibility**: Implementations MAY add custom fields with vendor-specific prefixes.

### 3.6 Security Object (`sec`)

**Structure**:
```json
{
  "alg": <string>,
  "kid": <string>,
  "hash": <string>,
  "sig": <string>,
  "enc": <object> (optional)
}
```

#### 3.6.1 Algorithm (`sec.alg`)

- **Type**: String
- **Required**: YES
- **Allowed Values**: `"ED25519"` | `"ECDSA_P256"`
- **Description**: Signature algorithm
- **Recommendations**:
  - `ED25519`: RECOMMENDED (faster, smaller signatures)
  - `ECDSA_P256`: OPTIONAL (for HSM compatibility)

#### 3.6.2 Key ID (`sec.kid`)

- **Type**: String
- **Required**: YES
- **Max Length**: 50 characters
- **Description**: Identifies which merchant key was used
- **Format**: Merchant-defined, typically `key-YYYY-NN`
- **Example**: `key-2025-01`

#### 3.6.3 Hash (`sec.hash`)

- **Type**: String
- **Required**: YES
- **Format**: Base64url-encoded SHA-256 hash (32 bytes → 43 chars)
- **Description**: SHA-256 hash of canonical core fields
- **Computation**:
  ```javascript
  const coreFields = {v, type, merchant, tx};
  const canonical = canonicalJSON(coreFields);
  const hashBytes = SHA256(canonical);
  const hash = base64url(hashBytes);
  ```

#### 3.6.4 Signature (`sec.sig`)

- **Type**: String
- **Required**: YES
- **Format**: Base64url-encoded signature
- **Length**:
  - ED25519: 64 bytes → 86 chars
  - ECDSA_P256: ~64-72 bytes → 86-96 chars
- **Computation**:
  ```javascript
  const hashBytes = base64url.decode(sec.hash);
  const sigBytes = Ed25519.sign(hashBytes, privateKey);
  const sig = base64url(sigBytes);
  ```

#### 3.6.5 Encryption (`sec.enc`)

- **Type**: Object
- **Required**: NO
- **Use**: When metadata fields are encrypted
- **Fields**:
  - `alg`: `"XCHACHA20_POLY1305"`
  - `fields`: Array of encrypted field paths (e.g., `["meta.encrypted"]`)
  - `nonce`: Base64url-encoded 24-byte nonce

---

## 4. Validation Rules

### 4.1 Structural Validation

**Rule SV-1**: Payload MUST be valid JSON
**Rule SV-2**: Required fields MUST be present
**Rule SV-3**: Field types MUST match specification
**Rule SV-4**: String fields MUST NOT exceed max length
**Rule SV-5**: Enum fields MUST contain allowed values

### 4.2 Semantic Validation

**Rule SM-1**: Dynamic QR MUST include `timestamp` and `expires_at`
**Rule SM-2**: Static QR MUST NOT include `timestamp` or `expires_at`
**Rule SM-3**: `expires_at` MUST be > `timestamp`
**Rule SM-4**: Expiry window (`expires_at - timestamp`) MUST be <= 600 seconds
**Rule SM-5**: `timestamp` MUST be within 60 seconds of current time

### 4.3 Cryptographic Validation

**Rule CR-1**: `sec.hash` MUST equal SHA-256 of canonical core fields
**Rule CR-2**: `sec.sig` MUST be valid signature over `sec.hash`
**Rule CR-3**: Signature MUST verify with merchant's public key
**Rule CR-4**: Public key MUST be valid for `merchant.id` and `sec.kid`
**Rule CR-5**: Public key MUST be within validity period

### 4.4 Validation Sequence

```
1. Parse OSQR string (extract version and payload)
2. Check version == 1
3. Base64url decode payload
4. Parse JSON
5. Structural validation (SV-1 through SV-5)
6. Semantic validation (SM-1 through SM-5)
7. Fetch merchant public key (merchant.id + sec.kid)
8. Reconstruct canonical core fields
9. Compute SHA-256 hash
10. Cryptographic validation (CR-1 through CR-5)
11. If all pass → VALID
12. If any fail → INVALID (with specific error code)
```

---

## 5. Cryptographic Specification

### 5.1 Ed25519 Signature (RECOMMENDED)

**Algorithm**: EdDSA with Curve25519

**References**:
- RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)

**Parameters**:
- Curve: edwards25519
- Hash: SHA-512 (internal to Ed25519)
- Key Size: 256 bits (32 bytes)
- Signature Size: 512 bits (64 bytes)

**Key Generation**:
```
(publicKey, privateKey) = Ed25519.generateKeyPair()
// publicKey: 32 bytes
// privateKey: 32 bytes (seed)
```

**Signing**:
```
message = base64url.decode(sec.hash)  // 32 bytes
signature = Ed25519.sign(message, privateKey)  // 64 bytes
sec.sig = base64url.encode(signature)
```

**Verification**:
```
message = base64url.decode(sec.hash)
signature = base64url.decode(sec.sig)
isValid = Ed25519.verify(signature, message, publicKey)
```

### 5.2 ECDSA P-256 Signature (OPTIONAL)

**Algorithm**: ECDSA with NIST P-256 curve and SHA-256

**References**:
- FIPS 186-4: Digital Signature Standard (DSS)

**Parameters**:
- Curve: secp256r1 (P-256)
- Hash: SHA-256
- Key Size: 256 bits (32 bytes)
- Signature Format: DER-encoded or raw (r||s)

**Key Generation**:
```
(publicKey, privateKey) = ECDSA_P256.generateKeyPair()
// publicKey: 65 bytes (uncompressed) or 33 bytes (compressed)
// privateKey: 32 bytes
```

**Signing**:
```
message = base64url.decode(sec.hash)
signature = ECDSA_P256.sign(message, privateKey)  // DER or raw
sec.sig = base64url.encode(signature)
```

**Verification**:
```
message = base64url.decode(sec.hash)
signature = base64url.decode(sec.sig)
isValid = ECDSA_P256.verify(signature, message, publicKey)
```

### 5.3 SHA-256 Hashing

**Algorithm**: Secure Hash Algorithm 256-bit

**Reference**: FIPS 180-4

**Input**: Canonical JSON string (UTF-8 encoded)
**Output**: 32 bytes (256 bits)

**Computation**:
```
canonical = canonicalJSON(coreFields)  // UTF-8 string
hashBytes = SHA256(canonical)  // 32 bytes
sec.hash = base64url.encode(hashBytes)  // 43 characters
```

### 5.4 Canonical JSON (RFC 8785)

**Purpose**: Ensure consistent serialization for hashing

**Rules**:
1. No insignificant whitespace
2. No trailing zeros in numbers
3. Unicode characters as `\uXXXX`
4. Object keys sorted lexicographically
5. UTF-8 encoding

**Example**:
```json
{"merchant":{"country":"MU","currency":"MUR","id":"urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000","name":"WEBYMIND CAFE"},"tx":{"amount":250.5,"expires_at":1766563270,"id":"TX-2025-11-24-0001","timestamp":1766563210},"type":"dynamic","v":1}
```

**Implementation**:
- JavaScript: `canonicalize` package
- Python: `canonicaljson` package
- Go: `github.com/gibson042/canonicaljson-go`
- Java: `com.fasterxml.jackson:jackson-dataformat-cbor`

---

## 6. Encoding Rules

### 6.1 Base64url (RFC 4648 Section 5)

**Alphabet**:
```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_
```

**Differences from standard Base64**:
- `+` → `-`
- `/` → `_`
- NO padding (`=`)

**Encoding**:
```javascript
function base64url(bytes) {
  return base64(bytes)
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=+$/, '');
}
```

**Decoding**:
```javascript
function decodeBase64url(str) {
  str = str.replace(/-/g, '+').replace(/_/g, '/');
  while (str.length % 4) str += '=';
  return base64Decode(str);
}
```

### 6.2 UTF-8 Encoding

All string fields MUST be valid UTF-8.

**Invalid Sequences**:
- Overlong encodings
- Surrogate halves (U+D800 to U+DFFF)
- Code points beyond U+10FFFF

### 6.3 Number Encoding

**In JSON**:
- No leading zeros (except `0` itself)
- No unnecessary decimal points (`250` not `250.0`)
- Maximum 2 decimal places for amounts
- No scientific notation

---

## 7. Error Codes

### 7.1 Parse Errors (1000-1099)

| Code | Name | Description |
|------|------|-------------|
| 1000 | `INVALID_FORMAT` | Not a valid OSQR string |
| 1001 | `UNSUPPORTED_VERSION` | Version not supported |
| 1002 | `INVALID_BASE64` | Base64url decoding failed |
| 1003 | `INVALID_JSON` | JSON parsing failed |
| 1004 | `MISSING_FIELD` | Required field missing |
| 1005 | `INVALID_TYPE` | Field type mismatch |

### 7.2 Validation Errors (1100-1199)

| Code | Name | Description |
|------|------|-------------|
| 1100 | `INVALID_MERCHANT_ID` | Merchant ID format invalid |
| 1101 | `INVALID_COUNTRY` | Country code invalid |
| 1102 | `INVALID_CURRENCY` | Currency code invalid |
| 1103 | `INVALID_AMOUNT` | Amount out of range |
| 1104 | `INVALID_TIMESTAMP` | Timestamp format or value invalid |
| 1105 | `INVALID_EXPIRY` | Expiry time invalid |
| 1106 | `EXPIRED` | QR code expired |
| 1107 | `FUTURE_TIMESTAMP` | Timestamp in future |
| 1108 | `EXPIRY_WINDOW_TOO_LONG` | Expiry window > 10 minutes |

### 7.3 Cryptographic Errors (1200-1299)

| Code | Name | Description |
|------|------|-------------|
| 1200 | `UNKNOWN_ALGORITHM` | Signature algorithm not supported |
| 1201 | `HASH_MISMATCH` | Computed hash ≠ sec.hash |
| 1202 | `SIGNATURE_INVALID` | Signature verification failed |
| 1203 | `KEY_NOT_FOUND` | Public key not in registry |
| 1204 | `KEY_EXPIRED` | Public key outside validity period |
| 1205 | `KEY_REVOKED` | Public key has been revoked |

### 7.4 Error Response Format

```json
{
  "error": {
    "code": 1202,
    "name": "SIGNATURE_INVALID",
    "message": "Signature verification failed for merchant XYZ",
    "details": {
      "merchant_id": "urn:osqr:merchant:uuid:...",
      "key_id": "key-2025-01"
    }
  }
}
```

---

## 8. Conformance Requirements

### 8.1 Conformance Levels

**Level 1 - Basic Compliance**:
- MUST support Ed25519 signatures
- MUST validate all required fields
- MUST check expiry for dynamic QR
- MUST verify signatures

**Level 2 - Full Compliance**:
- MUST support Ed25519 and ECDSA_P256
- MUST implement all validation rules
- MUST support optional metadata fields
- SHOULD support encryption (XChaCha20-Poly1305)

**Level 3 - Extended Compliance**:
- MUST support all Level 2 requirements
- MUST support custom extension fields
- MUST implement comprehensive error reporting
- MUST support key rotation

### 8.2 Test Suite

Implementations SHOULD pass the official OSQR test suite available at:
```
https://github.com/bestsocialdiary/opensecureqr/tree/main/test-vectors
```

**Test Categories**:
1. Valid payloads (static and dynamic)
2. Invalid formats
3. Expired QR codes
4. Tampered signatures
5. Modified amounts
6. Edge cases (min/max values)

### 8.3 Certification (Optional)

Third-party audits MAY be performed to certify implementations.

**Certification Criteria**:
- 100% test suite pass rate
- No critical vulnerabilities
- Proper key management
- Secure random number generation
- Side-channel attack resistance (for HSM implementations)

---

## Appendix A: ABNF Grammar

```abnf
osqr-string = "OSQR" version ":" encoded-payload
version = DIGIT  ; "1"
encoded-payload = 1*base64url-char
base64url-char = ALPHA / DIGIT / "-" / "_"
```

---

## Appendix B: Implementation Checklist

### For Merchant Systems (QR Generation)

- [ ] Generate Ed25519 key pair securely
- [ ] Register public key with payment processor
- [ ] Implement canonical JSON serialization
- [ ] Implement SHA-256 hashing
- [ ] Implement Ed25519 signing
- [ ] Generate transaction IDs uniquely
- [ ] Set appropriate expiry windows (60s for in-store)
- [ ] Encode payload as base64url
- [ ] Prefix with `OSQR1:`
- [ ] Generate QR code with error correction level M
- [ ] Handle signing errors gracefully
- [ ] Log all generated QR codes for audit

### For Wallet Applications (QR Verification)

- [ ] Implement QR code scanning
- [ ] Parse OSQR string format
- [ ] Base64url decode payload
- [ ] Parse and validate JSON structure
- [ ] Validate all required fields
- [ ] Fetch merchant public key from registry
- [ ] Implement canonical JSON serialization
- [ ] Compute SHA-256 hash
- [ ] Verify Ed25519 signature
- [ ] Check expiry for dynamic QR
- [ ] Display verified merchant details to user
- [ ] Handle all error codes appropriately
- [ ] Implement offline mode (cached keys)
- [ ] Log verification failures for security monitoring

---

## Appendix C: Reference Libraries

### JavaScript/TypeScript
- **Ed25519**: `@noble/ed25519`
- **SHA-256**: `crypto` (Node.js) or `@noble/hashes`
- **Canonical JSON**: `canonicalize`
- **Base64url**: `base64-url`
- **QR**: `qrcode` (generation), `@zxing/library` (scanning)

### Python
- **Ed25519**: `pynacl` or `cryptography`
- **SHA-256**: `hashlib`
- **Canonical JSON**: `canonicaljson`
- **Base64url**: `base64` (standard library)
- **QR**: `qrcode` (generation), `pyzbar` (scanning)

### Java
- **Ed25519**: `net.i2p.crypto:eddsa`
- **SHA-256**: `java.security.MessageDigest`
- **Canonical JSON**: `com.github.erosb:json-canonicalization`
- **Base64url**: `java.util.Base64`
- **QR**: `com.google.zxing:core`

### Go
- **Ed25519**: `crypto/ed25519` (standard library)
- **SHA-256**: `crypto/sha256` (standard library)
- **Canonical JSON**: `github.com/gibson042/canonicaljson-go`
- **Base64url**: `encoding/base64` (standard library)
- **QR**: `github.com/skip2/go-qrcode`

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-11 | Initial specification |

---

**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
**Copyright**: © 2024 Abu Bokor Siddick
