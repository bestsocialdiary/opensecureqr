# OSQR Security Analysis

**Version**: 1.0
**Last Updated**: November 2024

---

## Table of Contents

1. [Security Model](#1-security-model)
2. [Threat Analysis](#2-threat-analysis)
3. [Cryptographic Security](#3-cryptographic-security)
4. [Implementation Security](#4-implementation-security)
5. [Key Management](#5-key-management)
6. [Attack Scenarios](#6-attack-scenarios)
7. [Security Best Practices](#7-security-best-practices)
8. [Incident Response](#8-incident-response)
9. [Security Auditing](#9-security-auditing)
10. [Reporting Vulnerabilities](#10-reporting-vulnerabilities)

---

## 1. Security Model

### 1.1 Security Objectives

OSQR is designed to achieve the following security objectives:

**Integrity**: Prevent unauthorized modification of payment details
- Amount tampering
- Merchant ID modification
- Transaction metadata alteration

**Authentication**: Verify the identity of the merchant
- Prevent merchant impersonation
- Ensure QR code originated from legitimate merchant
- Enable user verification of merchant identity

**Non-Repudiation**: Prevent merchant from denying QR generation
- Cryptographic proof of merchant action
- Audit trail for dispute resolution

**Freshness**: Prevent replay of expired payment requests
- Time-bound validity for dynamic QR codes
- Protection against captured QR reuse

**Confidentiality** (Optional): Protect sensitive transaction metadata
- Encryption of customer information
- Privacy-preserving payment details

### 1.2 Threat Actors

**Opportunistic Attackers**:
- Limited technical skills
- Physical access to QR displays
- Goal: Redirect payments to own accounts
- Methods: QR sticker replacement, simple spoofing

**Organized Criminals**:
- Moderate technical skills
- Distributed operations
- Goal: Large-scale payment fraud
- Methods: Mass QR replacement, phishing campaigns

**Advanced Persistent Threats**:
- High technical skills
- Targeted attacks
- Goal: Compromise specific merchants/systems
- Methods: Key theft, system compromise, sophisticated MITM

**Insider Threats**:
- Legitimate access to merchant systems
- Goal: Fraudulent transactions, data theft
- Methods: Key misuse, transaction manipulation

### 1.3 Trust Model

**Trusted Components**:
- Merchant's private key storage
- Public key infrastructure/registry
- Cryptographic primitives (Ed25519, SHA-256)
- User's wallet application
- Device's operating system

**Untrusted Components**:
- Network transmission
- QR code display medium
- Physical environment
- Third-party applications

**Trust Assumptions**:
- Merchant private keys are kept confidential
- Public key registry is not malicious
- Cryptographic algorithms are unbroken
- Random number generators are secure
- User verifies displayed merchant details

---

## 2. Threat Analysis

### 2.1 QR Replacement Attack

**Description**: Attacker physically replaces legitimate QR code with fraudulent one.

**Attack Vector**:
1. Attacker prints QR code with own merchant ID
2. Overlays/replaces legitimate merchant's QR sticker
3. Customer scans malicious QR
4. Payment goes to attacker

**OSQR Mitigation**:
- Digital signature binds QR to legitimate merchant
- Attacker cannot sign with merchant's private key
- Verification will fail or show wrong merchant name
- User sees verified merchant identity before payment

**Residual Risk**: User doesn't verify displayed merchant name

**Recommendations**:
- Wallet apps MUST prominently display verified merchant name
- Use visual indicators (checkmark, verified badge)
- Educate users to check merchant identity

### 2.2 Amount Tampering

**Description**: Attacker modifies payment amount in QR code.

**Attack Vector**:
1. Attacker intercepts/scans legitimate QR
2. Decodes payload and modifies amount
3. Generates new QR with higher amount
4. Customer scans modified QR

**Traditional QR Impact**: Customer pays wrong amount

**OSQR Mitigation**:
- Amount is included in signed core fields
- Hash verification detects modification
- Signature verification fails
- Payment is blocked

**Residual Risk**: None (cryptographically prevented)

### 2.3 Replay Attack

**Description**: Attacker captures dynamic QR and reuses it later.

**Attack Vector**:
1. Attacker photographs dynamic QR at merchant A
2. Later, displays same QR at merchant B
3. Customer scans and pays
4. Payment goes to merchant A instead of B

**Traditional QR Impact**: Payment diverted to wrong merchant

**OSQR Mitigation**:
- Signed timestamp and expiry
- Verification checks current time vs expiry
- Expired QR codes are rejected
- Short validity windows (60 seconds) limit reuse opportunity

**Residual Risk**: Replay within validity window

**Additional Mitigations**:
- Geolocation verification (future)
- One-time transaction IDs tracked by backend
- Challenge-response protocols (future)

### 2.4 Merchant Impersonation

**Description**: Attacker creates QR with legitimate merchant's name but own payment details.

**Attack Vector**:
1. Attacker generates QR with famous merchant's name
2. Uses own merchant ID and signs with own key
3. Displays QR to customers
4. Customer thinks they're paying legitimate merchant

**Traditional QR Impact**: Customer defrauded

**OSQR Mitigation**:
- Signature verification against registered public key
- Merchant ID cryptographically bound to signature
- Public key registry ensures name-ID binding
- Verification fails for unregistered/mismatched merchants

**Residual Risk**: Compromised public key registry

**Recommendations**:
- Use decentralized registries (DIDs, blockchain)
- Certificate Transparency-style audit logs
- Multiple independent registries

### 2.5 Man-in-the-Middle (MITM)

**Description**: Attacker intercepts and modifies QR code in transit.

**Attack Vector**:
1. Merchant generates legitimate QR
2. QR displayed on screen or transmitted to customer
3. Attacker intercepts and modifies payload
4. Customer receives modified QR

**Traditional QR Impact**: Modified payment details

**OSQR Mitigation**:
- End-to-end signature from merchant to customer
- Any modification breaks signature
- No trust required in transmission channel
- Works over insecure networks

**Residual Risk**: None (cryptographically prevented)

### 2.6 Key Compromise

**Description**: Attacker gains access to merchant's private key.

**Attack Vector**:
1. Attacker steals private key via malware, insider, or breach
2. Generates fraudulent QR codes with stolen key
3. Signs with legitimate merchant's key
4. Verification succeeds

**OSQR Impact**: Attacker can generate valid QR codes

**Mitigations**:
- Hardware Security Modules (HSMs)
- Key rotation (annual or more frequent)
- Anomaly detection (unusual transaction patterns)
- Certificate revocation mechanisms
- Transparency logs for audit

**Recovery**:
- Immediate key revocation upon detection
- Public notification of compromise
- Forensic analysis of fraudulent transactions
- Re-key all systems

### 2.7 Downgrade Attack

**Description**: Attacker forces use of older, vulnerable version.

**Attack Vector**:
1. Future OSQR versions exist with enhanced security
2. Attacker modifies version field to `1`
3. Customer's wallet accepts older version
4. Exploits v1 vulnerabilities

**OSQR Mitigation**:
- Version field is signed (part of core fields)
- Modification breaks signature
- Wallets enforce minimum version policies

**Recommendations**:
- Version deprecation timeline
- Forced upgrades for critical vulnerabilities

### 2.8 Denial of Service

**Description**: Attacker prevents legitimate QR code usage.

**Attack Vectors**:
- Physical: Cover/damage QR code displays
- Digital: Flood public key registry with requests
- Cryptographic: Generate QR codes that crash parsers

**OSQR Impact**:
- Availability loss, not security breach
- Customer cannot complete payment

**Mitigations**:
- Rate limiting on registry
- Robust parsing (reject malformed payloads)
- Fallback payment methods
- Redundant QR displays

**Out of Scope**: DoS is availability issue, not addressed by OSQR

---

## 3. Cryptographic Security

### 3.1 Ed25519 Security

**Algorithm**: EdDSA with Curve25519

**Security Level**: 128-bit (equivalent to 3072-bit RSA)

**Known Attacks**: None practical
- Best attack: ~2^128 operations (infeasible)
- No significant weaknesses discovered since 2011

**Implementation Pitfalls**:
- ⚠️ **Poor RNG**: Weak random number generation compromises key generation
- ⚠️ **Side Channels**: Timing attacks if not using constant-time implementation
- ⚠️ **Key Reuse**: Never reuse ephemeral scalars

**Secure Practices**:
- ✅ Use reputable libraries (libsodium, TweetNaCl, noble-ed25519)
- ✅ Generate keys with cryptographically secure RNG
- ✅ Use constant-time implementations
- ✅ Validate public keys (check for low-order points)

**Library Recommendations**:
- **JavaScript**: `@noble/ed25519` (pure JS, audited)
- **Python**: `pynacl` (libsodium binding)
- **Go**: `crypto/ed25519` (standard library)
- **Rust**: `ed25519-dalek`

### 3.2 SHA-256 Security

**Algorithm**: SHA-2 family, 256-bit output

**Security Level**:
- Collision resistance: 128-bit
- Preimage resistance: 256-bit
- Second preimage resistance: 256-bit

**Known Attacks**: None practical
- Best collision attack: ~2^128 operations (infeasible)
- No practical preimage attacks

**Usage in OSQR**:
- Hash canonical JSON before signing
- Provides fixed-size input for signature algorithm
- Enables payload integrity verification

**Secure Practices**:
- ✅ Use standard library implementations
- ✅ Hash complete canonical representation
- ✅ Compare hashes in constant time

### 3.3 XChaCha20-Poly1305 Security (Optional)

**Algorithm**: AEAD cipher with 256-bit keys

**Security Level**: 256-bit

**Components**:
- **XChaCha20**: Stream cipher (confidentiality)
- **Poly1305**: MAC (authenticity)
- **AEAD**: Combined authenticated encryption

**Known Attacks**: None practical

**Usage in OSQR**:
- Optional encryption of sensitive metadata
- Requires secure key exchange (out of scope for v1.0)

**Implementation Pitfalls**:
- ⚠️ **Nonce Reuse**: CATASTROPHIC - reusing nonce with same key reveals plaintext
- ⚠️ **Weak Key Exchange**: Insecure key derivation negates encryption

**Secure Practices**:
- ✅ Generate random 24-byte nonce for each encryption
- ✅ Use secure key exchange (ECDH, pre-shared keys)
- ✅ Verify authentication tag before decryption
- ✅ Never reuse nonce with same key

### 3.4 Quantum Resistance

**Current Status**: OSQR v1.0 is NOT quantum-resistant

**Impact**:
- Ed25519: Vulnerable to Shor's algorithm (quantum computers)
- SHA-256: Grover's algorithm reduces security to 128-bit (still strong)

**Timeline**:
- Large-scale quantum computers: 10-30 years (estimate)
- OSQR v2.0 will support post-quantum signatures

**Planned Migration**:
- CRYSTALS-Dilithium (NIST PQC standard)
- Hybrid classical/post-quantum schemes
- Gradual transition with backward compatibility

**Current Recommendation**:
- Ed25519 is secure for foreseeable future
- Monitor NIST PQC standardization
- Plan migration for long-term deployments

---

## 4. Implementation Security

### 4.1 Secure Random Number Generation

**Critical Operations**:
- Key pair generation
- Nonce generation (for encryption)
- Transaction ID generation

**Requirements**:
- Use cryptographically secure RNG (CSPRNG)
- Properly seeded with entropy
- NOT pseudorandom (e.g., `Math.random()`)

**Platform-Specific**:
- **JavaScript (Node.js)**: `crypto.randomBytes()`
- **JavaScript (Browser)**: `crypto.getRandomValues()`
- **Python**: `secrets` module (NOT `random`)
- **Java**: `java.security.SecureRandom`
- **Go**: `crypto/rand`
- **Rust**: `rand::rngs::OsRng`

**Example (JavaScript)**:
```javascript
// ❌ INSECURE
const keyBytes = new Uint8Array(32);
for (let i = 0; i < 32; i++) {
  keyBytes[i] = Math.floor(Math.random() * 256);
}

// ✅ SECURE
import { randomBytes } from 'crypto';
const keyBytes = randomBytes(32);
```

### 4.2 Constant-Time Operations

**Vulnerable Operations**:
- Hash comparison (`sec.hash` vs computed)
- Signature verification
- Key comparison

**Attack**: Timing side-channels reveal information

**Mitigation**:
```javascript
// ❌ TIMING VULNERABLE
function compareHashes(a, b) {
  return a === b;  // Short-circuits on first difference
}

// ✅ CONSTANT-TIME
function constantTimeCompare(a, b) {
  if (a.length !== b.length) return false;
  let diff = 0;
  for (let i = 0; i < a.length; i++) {
    diff |= a.charCodeAt(i) ^ b.charCodeAt(i);
  }
  return diff === 0;
}
```

**Library Support**:
- **Node.js**: `crypto.timingSafeEqual()`
- **Python**: `hmac.compare_digest()`
- **Go**: `subtle.ConstantTimeCompare()`

### 4.3 Input Validation

**All Inputs Must Be Validated**:

```javascript
function validatePayload(payload) {
  // Type checks
  if (typeof payload.v !== 'number') throw new Error('Invalid version type');
  if (payload.v !== 1) throw new Error('Unsupported version');

  // Length checks
  if (payload.merchant.name.length > 50) throw new Error('Name too long');
  if (payload.merchant.id.length > 100) throw new Error('ID too long');

  // Format checks
  if (!/^[A-Z]{2}$/.test(payload.merchant.country)) throw new Error('Invalid country');
  if (!/^[A-Z]{3}$/.test(payload.merchant.currency)) throw new Error('Invalid currency');

  // Range checks
  if (payload.tx.amount < 0) throw new Error('Negative amount');

  // Expiry checks (dynamic QR)
  if (payload.type === 'dynamic') {
    const now = Math.floor(Date.now() / 1000);
    if (payload.tx.expires_at <= payload.tx.timestamp) throw new Error('Invalid expiry');
    if (payload.tx.expires_at - payload.tx.timestamp > 600) throw new Error('Window too long');
  }
}
```

### 4.4 Error Handling

**Security Principles**:
- Fail securely (reject on error, don't proceed)
- Don't leak sensitive information in errors
- Log errors for security monitoring

**Example**:
```javascript
// ❌ INSECURE - leaks private key
try {
  const sig = Ed25519.sign(hash, privateKey);
} catch (err) {
  throw new Error(`Signing failed with key ${privateKey}: ${err}`);
}

// ✅ SECURE
try {
  const sig = Ed25519.sign(hash, privateKey);
} catch (err) {
  logger.error('Signing failed', { keyId: 'key-2025-01' });
  throw new Error('Signature generation failed');
}
```

### 4.5 Dependency Security

**Risks**:
- Vulnerable dependencies
- Malicious packages
- Supply chain attacks

**Mitigations**:
- Regularly update dependencies
- Use `npm audit`, `pip-audit`, etc.
- Pin dependency versions
- Verify package signatures
- Use lock files (`package-lock.json`, `Pipfile.lock`)
- Monitor for CVEs

**Recommended Tools**:
- **JavaScript**: `npm audit`, Snyk, Dependabot
- **Python**: `safety`, `pip-audit`
- **Java**: OWASP Dependency-Check
- **Go**: `govulncheck`

---

## 5. Key Management

### 5.1 Key Generation

**Requirements**:
- Use cryptographically secure random number generator
- Generate on secure hardware (HSM recommended for high-value merchants)
- Never transmit private keys over network
- Immediately store in secure location

**Example (JavaScript)**:
```javascript
import { generateKeyPair } from '@noble/ed25519';

const { publicKey, privateKey } = await generateKeyPair();

// Store private key in encrypted keystore
await secureKeystore.store('merchant-key-2025-01', privateKey, {
  encrypted: true,
  masterKey: masterKeyFromHSM
});

// Publish public key to registry
await registry.publish({
  merchantId: 'urn:osqr:merchant:uuid:...',
  keyId: 'key-2025-01',
  publicKey: bytesToBase64url(publicKey),
  validFrom: '2025-01-01T00:00:00Z',
  validUntil: '2026-01-01T00:00:00Z'
});
```

### 5.2 Key Storage

**Options by Security Level**:

**Level 1 - Software (Basic)**:
- Encrypted file or database
- OS keychain/keystore
- Environment variables (NOT RECOMMENDED)

**Level 2 - Protected Software**:
- Encrypted key vault (HashiCorp Vault, AWS KMS)
- Hardware-backed keystore (Android Keystore, iOS Keychain)
- Smart cards

**Level 3 - Hardware Security Module (HSM)**:
- Dedicated cryptographic hardware
- Keys never leave device
- Tamper-resistant
- FIPS 140-2 Level 2+ certified

**Recommendations by Merchant Type**:
- **Small merchants**: OS keychain + backup
- **Medium merchants**: Cloud KMS (AWS KMS, Google Cloud KMS)
- **Large merchants/PSPs**: HSM (Thales, Utimaco, AWS CloudHSM)

### 5.3 Key Rotation

**Policy**:
- Rotate keys annually (RECOMMENDED)
- Rotate immediately upon suspected compromise
- Rotate when employee with access leaves

**Process**:
1. Generate new key pair (e.g., `key-2026-01`)
2. Publish new public key to registry with future `validFrom`
3. Begin signing with new key after `validFrom`
4. Keep old key active during grace period (30-60 days)
5. Mark old key as expired in registry
6. Archive old key for historical verification (do not delete)

**Example Timeline**:
```
2025-01-01: key-2025-01 becomes valid
2025-11-01: Generate key-2026-01
2025-11-15: Publish key-2026-01 (validFrom: 2026-01-01)
2026-01-01: Start using key-2026-01
2026-02-01: Mark key-2025-01 as expired (keep for verification)
```

### 5.4 Key Backup and Recovery

**Backup Strategy**:
- Encrypted backup of private keys
- Multiple geographic locations
- Offline copies (cold storage)
- Split knowledge (Shamir Secret Sharing)

**Recovery Procedure**:
1. Verify identity of requestor (multiple factors)
2. Retrieve encrypted backup
3. Decrypt with master key from HSM
4. Restore to new secure storage
5. Test signature generation
6. Audit log all recovery operations

**Example (Shamir Secret Sharing)**:
```javascript
import { split, combine } from 'shamirs-secret-sharing';

// Split private key into 5 shares, require 3 to recover
const shares = split(privateKey, { shares: 5, threshold: 3 });

// Distribute shares to different custodians
await storeShare(shares[0], 'custodian-A');
await storeShare(shares[1], 'custodian-B');
await storeShare(shares[2], 'custodian-C');
await storeShare(shares[3], 'custodian-D');
await storeShare(shares[4], 'custodian-E');

// Recovery: collect any 3 shares
const recovered = combine([shares[0], shares[2], shares[4]]);
```

### 5.5 Key Revocation

**Triggers**:
- Confirmed compromise
- Suspected compromise
- Insider threat
- Regulatory requirement

**Process**:
1. Immediately mark key as revoked in registry
2. Notify all payment processors/wallets
3. Block new QR generation with revoked key
4. Continue accepting for historical verification (timestamped)
5. Generate and publish new key
6. Investigate root cause
7. Public disclosure (if warranted)

**CRL/OCSP** (Future):
- Certificate Revocation List for offline verification
- Online Certificate Status Protocol for real-time checks

---

## 6. Attack Scenarios

### Scenario 1: Coffee Shop QR Sticker Replacement

**Setup**:
- Small coffee shop uses static OSQR on printed sticker
- Sticker placed on counter near register

**Attack**:
1. Attacker prints own QR code sticker
2. Overlays on legitimate sticker when staff not looking
3. Customer scans malicious QR
4. Payment goes to attacker

**Detection**:
- Wallet shows attacker's merchant name (not "Coffee Shop")
- Signature verification succeeds (but for wrong merchant)
- Customer notices name mismatch (if vigilant)

**Prevention**:
- Educate customers to verify merchant name
- Use tamper-evident stickers
- Display QR on secure medium (screen, laminated card)
- Regular inspection of QR codes

**OSQR Effectiveness**: ✅ Prevents if user verifies name

---

### Scenario 2: Restaurant Amount Tampering

**Setup**:
- Restaurant generates dynamic OSQR for $25.50 bill
- Displays on tablet screen

**Attack**:
1. Malicious waiter photographs QR before showing customer
2. Decodes payload, increases amount to $250.50
3. Regenerates QR and shows to customer

**Detection**:
- Signature verification fails (attacker can't sign)
- Wallet rejects QR as invalid
- Payment blocked

**OSQR Effectiveness**: ✅ Completely prevents

---

### Scenario 3: E-commerce Replay Attack

**Setup**:
- Online store generates dynamic OSQR for checkout
- 5-minute expiry window

**Attack**:
1. Attacker places order for $10 item
2. Receives QR code, saves it
3. Later, attacker places $1000 order
4. At checkout, shows saved $10 QR code
5. Merchant processes payment, ships $1000 order

**Detection**:
- Wallet shows $10 amount (not $1000)
- Merchant backend correlates QR `tx.id` with order
- Mismatch detected, order cancelled

**Prevention**:
- Backend validates `tx.id` matches order
- Short expiry windows
- One-time use enforcement

**OSQR Effectiveness**: ⚠️ Partial (requires backend correlation)

---

### Scenario 4: Public Key Registry Compromise

**Setup**:
- Centralized public key registry
- Attacker compromises registry database

**Attack**:
1. Attacker replaces legitimate merchant public keys with own
2. Generates QR codes with own private key
3. Wallet fetches compromised public key
4. Signature verification succeeds
5. Payment diverted

**Impact**: Complete compromise

**Mitigations**:
- Decentralized registry (blockchain, DID)
- Certificate Transparency logs (append-only, auditable)
- Multi-registry verification
- DNSSEC for DNS-based registries

**OSQR Effectiveness**: ❌ Vulnerable to PKI compromise

**Future Work**: DID-based identifiers (v2.0)

---

### Scenario 5: Merchant Key Theft via Malware

**Setup**:
- Merchant stores private key in software keystore
- POS system infected with malware

**Attack**:
1. Malware exfiltrates private key
2. Attacker generates fraudulent QR codes offline
3. Distributes via phishing, fake websites
4. Customers scan and pay

**Detection**:
- Unusual transaction patterns (time, location, amount)
- Customer complaints
- Forensic analysis

**Recovery**:
- Immediate key revocation
- Notify customers
- Investigate fraudulent transactions
- Re-key all systems

**Prevention**:
- HSM storage (key never leaves device)
- Endpoint protection
- Least privilege access
- Regular security audits

**OSQR Effectiveness**: ⚠️ Cannot prevent key theft, but enables detection and recovery

---

## 7. Security Best Practices

### 7.1 For Merchants

**Key Management**:
- ✅ Use HSM for high-value transactions
- ✅ Rotate keys annually
- ✅ Backup keys securely (encrypted, multiple locations)
- ✅ Never log or transmit private keys
- ✅ Implement key revocation procedures

**QR Generation**:
- ✅ Use short expiry windows (60s for in-store, 300s for online)
- ✅ Generate unique transaction IDs
- ✅ Log all generated QR codes for audit
- ✅ Use secure random number generation
- ✅ Validate all input data before signing

**Operational Security**:
- ✅ Monitor for unusual transaction patterns
- ✅ Implement fraud detection
- ✅ Regular security audits
- ✅ Incident response plan
- ✅ Employee training on key security

**Physical Security**:
- ✅ Use tamper-evident QR displays
- ✅ Regularly inspect static QR codes
- ✅ Display QR on secure devices (not paper when possible)
- ✅ CCTV coverage of payment areas

### 7.2 For Wallet Developers

**Verification**:
- ✅ Always verify signatures before displaying payment details
- ✅ Check expiry for dynamic QR
- ✅ Validate all fields (format, range, type)
- ✅ Use constant-time comparison for hashes
- ✅ Reject on ANY verification failure (no graceful degradation)

**User Interface**:
- ✅ Prominently display verified merchant name
- ✅ Show security indicators (checkmark, "Verified" badge)
- ✅ Highlight unusual amounts or merchants
- ✅ Require explicit user confirmation before payment
- ✅ Display all transaction details clearly

**Error Handling**:
- ✅ Clear error messages for users
- ✅ Never proceed on verification failure
- ✅ Log security events for monitoring
- ✅ Provide actionable guidance (e.g., "Contact merchant")

**Privacy**:
- ✅ Don't leak payment details in logs
- ✅ Minimize data retention
- ✅ Respect user privacy settings
- ✅ Secure communication with backends

### 7.3 For Payment Processors

**Registry Security**:
- ✅ Authenticate merchant registration
- ✅ Verify merchant identity (KYC)
- ✅ Implement access controls
- ✅ Audit all registry modifications
- ✅ Rate limiting to prevent DoS

**Monitoring**:
- ✅ Detect anomalous transaction patterns
- ✅ Real-time fraud detection
- ✅ Alert on suspicious key usage
- ✅ Transparency logs for public keys

**Incident Response**:
- ✅ 24/7 security operations center
- ✅ Rapid key revocation process
- ✅ Communication plan for breaches
- ✅ Forensic capabilities

---

## 8. Incident Response

### 8.1 Suspected Key Compromise

**Detection Indicators**:
- Unusual transaction volumes or patterns
- Transactions from unexpected locations
- Customer reports of unauthorized payments
- Security alerts from monitoring systems

**Immediate Actions** (within 1 hour):
1. Isolate affected systems
2. Revoke compromised key in registry
3. Generate new key pair
4. Publish new public key
5. Notify payment processors

**Investigation** (within 24 hours):
1. Forensic analysis of key usage logs
2. Identify scope of compromise
3. Determine root cause
4. Identify fraudulent transactions

**Recovery** (within 72 hours):
1. Deploy new keys to all systems
2. Verify key rotation completed
3. Monitor for continued abuse
4. Refund affected customers

**Post-Incident** (within 2 weeks):
1. Public disclosure (if material)
2. Improve security controls
3. Update incident response plan
4. Security training for staff

### 8.2 Registry Compromise

**Detection**:
- Unexpected public key changes
- Customer verification failures
- Audit log anomalies

**Response**:
1. Take registry offline
2. Notify all merchants and wallets
3. Switch to backup/secondary registry
4. Forensic analysis
5. Restore from clean backup
6. Enhanced monitoring
7. Public disclosure

### 8.3 Vulnerability Disclosure

**If vulnerability discovered in OSQR spec or implementation**:

1. **Report** to security team (see section 10)
2. **Triage** within 24 hours
3. **Fix** developed and tested
4. **Coordinate** disclosure with stakeholders
5. **Patch** released to all implementations
6. **Public disclosure** after 90 days or when patch deployed (whichever first)
7. **CVE** assignment if applicable

---

## 9. Security Auditing

### 9.1 Code Audits

**Frequency**: Annually + after major changes

**Scope**:
- Cryptographic implementations
- Key management
- Input validation
- Error handling
- Randomness generation

**Auditors**: Third-party security firms with crypto expertise

**Output**: Public report with findings and remediations

### 9.2 Penetration Testing

**Frequency**: Bi-annually

**Scenarios**:
- QR replacement attacks
- Amount tampering attempts
- Replay attacks
- MITM simulations
- Key extraction attempts

**Methods**:
- Black-box (external attacker perspective)
- Gray-box (limited insider knowledge)
- White-box (full system access)

### 9.3 Continuous Monitoring

**Metrics**:
- Signature verification failure rate
- Expired QR scan attempts
- Public key lookup failures
- Unusual transaction patterns
- Error rates by type

**Alerting**:
- Spike in verification failures
- Key revocation events
- Registry modifications
- Anomalous transaction volumes

---

## 10. Reporting Vulnerabilities

### 10.1 Responsible Disclosure

If you discover a security vulnerability in OSQR:

**DO**:
- Report privately to security team
- Provide detailed reproduction steps
- Allow reasonable time for fix (90 days)
- Coordinate public disclosure

**DON'T**:
- Publicly disclose before fix
- Exploit for malicious purposes
- Demand payment (we don't pay bounties currently)

### 10.2 Contact

**Email**: security@bestsocialdiary.com (GPG key available)
**PGP Fingerprint**: [To be added]

**Response SLA**:
- Acknowledgment: 24 hours
- Initial triage: 72 hours
- Status updates: Weekly

### 10.3 Hall of Fame

We recognize security researchers who responsibly disclose vulnerabilities:
- [To be added as vulnerabilities are reported and fixed]

---

## Appendix A: Security Checklist

### Merchant Implementation

- [ ] Private keys generated with CSPRNG
- [ ] Private keys stored in HSM or encrypted keystore
- [ ] Key rotation policy implemented (annual)
- [ ] Key backup and recovery procedures documented
- [ ] Transaction IDs are unique and unpredictable
- [ ] Expiry windows appropriate for use case (60s in-store)
- [ ] All input data validated before signing
- [ ] Signature generation errors handled securely
- [ ] Audit logging for all QR generations
- [ ] Monitoring for unusual transaction patterns
- [ ] Incident response plan documented and tested
- [ ] Staff trained on key security

### Wallet Implementation

- [ ] Signature verification mandatory (no bypass)
- [ ] Expiry checked for dynamic QR
- [ ] All fields validated (format, type, range)
- [ ] Constant-time hash comparison
- [ ] Public key fetching over HTTPS with cert validation
- [ ] Public keys cached securely
- [ ] Merchant name displayed prominently
- [ ] Security indicators visible to user
- [ ] Verification failures block payment
- [ ] Clear error messages for users
- [ ] Security events logged
- [ ] Dependencies regularly updated

### Payment Processor / Registry

- [ ] Merchant identity verification (KYC)
- [ ] Access controls on registry modifications
- [ ] Audit logging for all key operations
- [ ] Rate limiting on registry API
- [ ] HTTPS with strong TLS config
- [ ] Public key validity periods enforced
- [ ] Key revocation mechanism implemented
- [ ] Transparency logs for auditability
- [ ] Fraud detection and monitoring
- [ ] 24/7 security operations
- [ ] Incident response plan
- [ ] Regular security audits

---

## Appendix B: Cryptographic Parameters

### Ed25519

- **Curve**: edwards25519
- **Field**: GF(2^255 - 19)
- **Order**: 2^252 + 27742317777372353535851937790883648493
- **Cofactor**: 8
- **Base point**: (x, y) where y = 4/5 (mod p)
- **Key size**: 256 bits (32 bytes)
- **Signature size**: 512 bits (64 bytes)
- **Security level**: 128 bits

### SHA-256

- **Block size**: 512 bits
- **Output size**: 256 bits
- **Rounds**: 64
- **Security level**: 128-bit collision resistance, 256-bit preimage

### XChaCha20-Poly1305

- **Key size**: 256 bits (32 bytes)
- **Nonce size**: 192 bits (24 bytes)
- **Tag size**: 128 bits (16 bytes)
- **Security level**: 256-bit confidentiality, 128-bit authenticity

---

**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
**Copyright**: © 2024 Abu Bokor Siddick

For updates and discussions: https://github.com/bestsocialdiary/opensecureqr
