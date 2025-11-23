# OSQR Implementation Guide

**Version**: 1.0
**Target Audience**: Developers implementing OSQR generators and validators
**Last Updated**: November 2024

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Merchant Implementation (QR Generation)](#2-merchant-implementation-qr-generation)
3. [Wallet Implementation (QR Verification)](#3-wallet-implementation-qr-verification)
4. [Testing Your Implementation](#4-testing-your-implementation)
5. [Language-Specific Examples](#5-language-specific-examples)
6. [Common Pitfalls](#6-common-pitfalls)
7. [Performance Optimization](#7-performance-optimization)
8. [Migration Guide](#8-migration-guide)

---

## 1. Getting Started

### 1.1 Prerequisites

**Knowledge**:
- Basic cryptography concepts (digital signatures, hashing)
- JSON data format
- Base64 encoding
- QR code generation/scanning

**Development Environment**:
- Your preferred programming language (JS, Python, Java, Go, etc.)
- Package manager (npm, pip, Maven, go get)
- Code editor

### 1.2 Choose Your Role

**Merchant/POS System**: Generate OSQR codes for payment collection
→ See Section 2

**Wallet/Payment App**: Scan and verify OSQR codes
→ See Section 3

**Payment Processor**: Manage public key registry
→ See Appendix A

### 1.3 Install Dependencies

**JavaScript**:
```bash
npm install @noble/ed25519 canonicalize qrcode
```

**Python**:
```bash
pip install pynacl canonicaljson qrcode[pil]
```

**Java**:
```xml
<dependency>
  <groupId>net.i2p.crypto</groupId>
  <artifactId>eddsa</artifactId>
  <version>0.3.0</version>
</dependency>
```

**Go**:
```bash
go get github.com/gibson042/canonicaljson-go
go get github.com/skip2/go-qrcode
```

---

## 2. Merchant Implementation (QR Generation)

### 2.1 Step-by-Step Guide

#### Step 1: Generate Key Pair

```javascript
import { ed25519 } from '@noble/curves/ed25519';

// Generate new key pair
const privateKey = ed25519.utils.randomPrivateKey();
const publicKey = ed25519.getPublicKey(privateKey);

// Store private key securely (HSM, encrypted keystore)
await keystore.store('merchant-private-key', privateKey);

// Publish public key to registry
await registry.publish({
  merchantId: 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
  keyId: 'key-2025-01',
  publicKey: Buffer.from(publicKey).toString('base64url'),
  validFrom: '2025-01-01T00:00:00Z',
  validUntil: '2026-01-01T00:00:00Z'
});
```

#### Step 2: Create Payload Object

**Dynamic QR (time-limited)**:
```javascript
const payload = {
  v: 1,
  type: 'dynamic',
  merchant: {
    id: 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
    name: 'WEBYMIND CAFE',
    country: 'MU',
    currency: 'MUR'
  },
  tx: {
    id: `TX-${Date.now()}-${randomId()}`, // Unique ID
    amount: 250.50,
    timestamp: Math.floor(Date.now() / 1000),
    expires_at: Math.floor(Date.now() / 1000) + 60 // 60 seconds
  },
  meta: {
    note: 'Latte + croissant',
    pos_id: 'POS-1234'
  }
};
```

**Static QR (persistent)**:
```javascript
const payload = {
  v: 1,
  type: 'static',
  merchant: {
    id: 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
    name: 'WEBYMIND CAFE',
    country: 'MU',
    currency: 'MUR'
  },
  tx: {
    amount: 0, // User enters amount
    amount_editable: true,
    min_amount: 10.00,
    max_amount: 10000.00
  },
  meta: {
    note: 'Payment to WEBYMIND CAFE'
  }
};
```

#### Step 3: Compute Hash and Signature

```javascript
import canonicalize from 'canonicalize';
import { createHash } from 'crypto';

// Extract core fields for signing
const coreFields = {
  v: payload.v,
  type: payload.type,
  merchant: payload.merchant,
  tx: payload.tx
};

// Canonicalize JSON (RFC 8785)
const canonical = canonicalize(coreFields);

// Compute SHA-256 hash
const hashBytes = createHash('sha256')
  .update(canonical, 'utf8')
  .digest();

// Sign hash with Ed25519
const signature = ed25519.sign(hashBytes, privateKey);

// Add security object to payload
payload.sec = {
  alg: 'ED25519',
  kid: 'key-2025-01',
  hash: Buffer.from(hashBytes).toString('base64url'),
  sig: Buffer.from(signature).toString('base64url')
};
```

#### Step 4: Encode as OSQR String

```javascript
// Serialize full payload to JSON
const payloadJson = JSON.stringify(payload);

// Base64url encode
const encodedPayload = Buffer.from(payloadJson, 'utf8')
  .toString('base64url');

// Create OSQR string
const osqrString = `OSQR1:${encodedPayload}`;

console.log(osqrString);
// Output: OSQR1:eyJ2IjoxLCJ0eXBlIjoiZHluYW1pYyI...
```

#### Step 5: Generate QR Code

```javascript
import QRCode from 'qrcode';

// Generate QR code image
await QRCode.toFile('payment-qr.png', osqrString, {
  errorCorrectionLevel: 'M',
  type: 'png',
  width: 300
});

// Or display on canvas (browser)
await QRCode.toCanvas(canvasElement, osqrString, {
  errorCorrectionLevel: 'M',
  width: 300
});
```

### 2.2 Complete Example (JavaScript)

```javascript
import { ed25519 } from '@noble/curves/ed25519';
import canonicalize from 'canonicalize';
import { createHash } from 'crypto';
import QRCode from 'qrcode';

class OSQRGenerator {
  constructor(privateKey, keyId) {
    this.privateKey = privateKey;
    this.keyId = keyId;
  }

  generateDynamic(merchantInfo, transactionInfo, metadata = {}) {
    // Build payload
    const payload = {
      v: 1,
      type: 'dynamic',
      merchant: merchantInfo,
      tx: {
        id: transactionInfo.id,
        amount: transactionInfo.amount,
        timestamp: Math.floor(Date.now() / 1000),
        expires_at: Math.floor(Date.now() / 1000) + (transactionInfo.expiresIn || 60)
      },
      meta: metadata
    };

    // Sign payload
    this._signPayload(payload);

    // Encode
    return this._encodePayload(payload);
  }

  generateStatic(merchantInfo, amountConfig, metadata = {}) {
    const payload = {
      v: 1,
      type: 'static',
      merchant: merchantInfo,
      tx: amountConfig,
      meta: metadata
    };

    this._signPayload(payload);
    return this._encodePayload(payload);
  }

  _signPayload(payload) {
    // Extract core fields
    const coreFields = {
      v: payload.v,
      type: payload.type,
      merchant: payload.merchant,
      tx: payload.tx
    };

    // Canonicalize and hash
    const canonical = canonicalize(coreFields);
    const hashBytes = createHash('sha256')
      .update(canonical, 'utf8')
      .digest();

    // Sign
    const signature = ed25519.sign(hashBytes, this.privateKey);

    // Add security object
    payload.sec = {
      alg: 'ED25519',
      kid: this.keyId,
      hash: Buffer.from(hashBytes).toString('base64url'),
      sig: Buffer.from(signature).toString('base64url')
    };
  }

  _encodePayload(payload) {
    const payloadJson = JSON.stringify(payload);
    const encodedPayload = Buffer.from(payloadJson, 'utf8')
      .toString('base64url');
    return `OSQR1:${encodedPayload}`;
  }

  async generateQRImage(osqrString, outputPath) {
    await QRCode.toFile(outputPath, osqrString, {
      errorCorrectionLevel: 'M',
      width: 300
    });
  }
}

// Usage
const privateKey = ed25519.utils.randomPrivateKey();
const generator = new OSQRGenerator(privateKey, 'key-2025-01');

const osqr = generator.generateDynamic(
  {
    id: 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
    name: 'WEBYMIND CAFE',
    country: 'MU',
    currency: 'MUR'
  },
  {
    id: 'TX-' + Date.now(),
    amount: 250.50,
    expiresIn: 60
  },
  {
    note: 'Latte + croissant'
  }
);

await generator.generateQRImage(osqr, 'payment.png');
console.log('QR Code generated:', osqr);
```

---

## 3. Wallet Implementation (QR Verification)

### 3.1 Step-by-Step Guide

#### Step 1: Scan QR Code

```javascript
import { BrowserQRCodeReader } from '@zxing/browser';

const codeReader = new BrowserQRCodeReader();

// Start scanning
const result = await codeReader.decodeOnceFromVideoDevice(
  undefined, // Use default camera
  videoElement
);

const osqrString = result.getText();
```

#### Step 2: Parse OSQR String

```javascript
function parseOSQR(osqrString) {
  // Validate format
  if (!osqrString.startsWith('OSQR')) {
    throw new Error('Invalid OSQR format');
  }

  // Extract version and payload
  const [prefix, version, encodedPayload] = osqrString.match(/^OSQR(\d):(.+)$/);

  if (version !== '1') {
    throw new Error(`Unsupported version: ${version}`);
  }

  // Decode Base64url
  const payloadJson = Buffer.from(encodedPayload, 'base64url')
    .toString('utf8');

  // Parse JSON
  const payload = JSON.parse(payloadJson);

  return payload;
}
```

#### Step 3: Validate Payload Structure

```javascript
function validatePayload(payload) {
  // Required fields
  if (!payload.v || payload.v !== 1) {
    throw new Error('Invalid version');
  }

  if (!['static', 'dynamic'].includes(payload.type)) {
    throw new Error('Invalid type');
  }

  // Merchant fields
  if (!payload.merchant?.id || !payload.merchant?.name) {
    throw new Error('Missing merchant fields');
  }

  if (!/^[A-Z]{2}$/.test(payload.merchant.country)) {
    throw new Error('Invalid country code');
  }

  if (!/^[A-Z]{3}$/.test(payload.merchant.currency)) {
    throw new Error('Invalid currency code');
  }

  // Transaction fields
  if (typeof payload.tx?.amount !== 'number' || payload.tx.amount < 0) {
    throw new Error('Invalid amount');
  }

  // Dynamic QR validation
  if (payload.type === 'dynamic') {
    if (!payload.tx.timestamp || !payload.tx.expires_at) {
      throw new Error('Missing timestamp/expiry');
    }

    const now = Math.floor(Date.now() / 1000);

    if (payload.tx.timestamp > now + 60) {
      throw new Error('Future timestamp');
    }

    if (payload.tx.expires_at <= payload.tx.timestamp) {
      throw new Error('Invalid expiry');
    }

    if (payload.tx.expires_at < now) {
      throw new Error('QR code expired');
    }

    if (payload.tx.expires_at - payload.tx.timestamp > 600) {
      throw new Error('Expiry window too long');
    }
  }

  // Security fields
  if (!payload.sec?.alg || !payload.sec?.kid || !payload.sec?.hash || !payload.sec?.sig) {
    throw new Error('Missing security fields');
  }

  return true;
}
```

#### Step 4: Fetch Merchant Public Key

```javascript
async function fetchPublicKey(merchantId, keyId) {
  // Fetch from registry (with caching)
  const cacheKey = `${merchantId}:${keyId}`;

  // Check cache first
  let publicKeyInfo = await cache.get(cacheKey);

  if (!publicKeyInfo) {
    // Fetch from registry
    const response = await fetch(
      `https://registry.example.com/keys/${encodeURIComponent(merchantId)}/${keyId}`
    );

    if (!response.ok) {
      throw new Error('Public key not found');
    }

    publicKeyInfo = await response.json();

    // Cache for 24 hours
    await cache.set(cacheKey, publicKeyInfo, 86400);
  }

  // Validate key validity period
  const now = new Date();
  const validFrom = new Date(publicKeyInfo.validFrom);
  const validUntil = new Date(publicKeyInfo.validUntil);

  if (now < validFrom || now > validUntil) {
    throw new Error('Public key expired or not yet valid');
  }

  // Decode public key
  const publicKey = Buffer.from(publicKeyInfo.publicKey, 'base64url');

  return publicKey;
}
```

#### Step 5: Verify Signature

```javascript
import { ed25519 } from '@noble/curves/ed25519';
import canonicalize from 'canonicalize';
import { createHash, timingSafeEqual } from 'crypto';

async function verifySignature(payload, publicKey) {
  // Extract core fields
  const coreFields = {
    v: payload.v,
    type: payload.type,
    merchant: payload.merchant,
    tx: payload.tx
  };

  // Canonicalize
  const canonical = canonicalize(coreFields);

  // Compute hash
  const computedHashBytes = createHash('sha256')
    .update(canonical, 'utf8')
    .digest();

  // Verify hash matches
  const payloadHashBytes = Buffer.from(payload.sec.hash, 'base64url');

  if (!timingSafeEqual(computedHashBytes, payloadHashBytes)) {
    throw new Error('Hash mismatch');
  }

  // Verify signature
  const signatureBytes = Buffer.from(payload.sec.sig, 'base64url');

  const isValid = ed25519.verify(
    signatureBytes,
    computedHashBytes,
    publicKey
  );

  if (!isValid) {
    throw new Error('Invalid signature');
  }

  return true;
}
```

#### Step 6: Display Verified Details

```javascript
function displayPaymentDetails(payload) {
  // Show verified merchant info
  console.log('✓ Verified Merchant');
  console.log('Name:', payload.merchant.name);
  console.log('Country:', payload.merchant.country);
  console.log('Amount:', payload.tx.amount, payload.merchant.currency);

  if (payload.meta?.note) {
    console.log('Note:', payload.meta.note);
  }

  if (payload.type === 'dynamic') {
    const expiresIn = payload.tx.expires_at - Math.floor(Date.now() / 1000);
    console.log('Expires in:', expiresIn, 'seconds');
  }

  // UI implementation
  showPaymentConfirmation({
    merchantName: payload.merchant.name,
    amount: `${payload.tx.amount} ${payload.merchant.currency}`,
    note: payload.meta?.note,
    verified: true,
    expiresIn: payload.type === 'dynamic' ?
      payload.tx.expires_at - Math.floor(Date.now() / 1000) : null
  });
}
```

### 3.2 Complete Example (JavaScript)

```javascript
import { ed25519 } from '@noble/curves/ed25519';
import canonicalize from 'canonicalize';
import { createHash, timingSafeEqual } from 'crypto';
import { BrowserQRCodeReader } from '@zxing/browser';

class OSQRVerifier {
  constructor(registryUrl) {
    this.registryUrl = registryUrl;
    this.publicKeyCache = new Map();
  }

  async scanAndVerify(videoElement) {
    // Scan QR code
    const codeReader = new BrowserQRCodeReader();
    const result = await codeReader.decodeOnceFromVideoDevice(
      undefined,
      videoElement
    );

    const osqrString = result.getText();

    // Verify
    return await this.verify(osqrString);
  }

  async verify(osqrString) {
    // Parse
    const payload = this._parseOSQR(osqrString);

    // Validate structure
    this._validatePayload(payload);

    // Fetch public key
    const publicKey = await this._fetchPublicKey(
      payload.merchant.id,
      payload.sec.kid
    );

    // Verify signature
    await this._verifySignature(payload, publicKey);

    // Return verified payload
    return {
      verified: true,
      merchant: payload.merchant,
      transaction: payload.tx,
      metadata: payload.meta,
      type: payload.type
    };
  }

  _parseOSQR(osqrString) {
    if (!osqrString.startsWith('OSQR')) {
      throw new Error('INVALID_FORMAT: Not an OSQR code');
    }

    const match = osqrString.match(/^OSQR(\d):(.+)$/);
    if (!match) {
      throw new Error('INVALID_FORMAT: Malformed OSQR string');
    }

    const [, version, encodedPayload] = match;

    if (version !== '1') {
      throw new Error(`UNSUPPORTED_VERSION: Version ${version}`);
    }

    try {
      const payloadJson = Buffer.from(encodedPayload, 'base64url')
        .toString('utf8');
      return JSON.parse(payloadJson);
    } catch (err) {
      throw new Error('INVALID_JSON: Failed to parse payload');
    }
  }

  _validatePayload(payload) {
    // Version
    if (payload.v !== 1) {
      throw new Error('INVALID_VERSION');
    }

    // Type
    if (!['static', 'dynamic'].includes(payload.type)) {
      throw new Error('INVALID_TYPE');
    }

    // Merchant
    if (!payload.merchant?.id || !payload.merchant?.name) {
      throw new Error('MISSING_FIELD: merchant.id or merchant.name');
    }

    if (!/^[A-Z]{2}$/.test(payload.merchant.country)) {
      throw new Error('INVALID_COUNTRY');
    }

    if (!/^[A-Z]{3}$/.test(payload.merchant.currency)) {
      throw new Error('INVALID_CURRENCY');
    }

    // Transaction
    if (typeof payload.tx?.amount !== 'number' || payload.tx.amount < 0) {
      throw new Error('INVALID_AMOUNT');
    }

    // Dynamic QR specific
    if (payload.type === 'dynamic') {
      const now = Math.floor(Date.now() / 1000);

      if (!payload.tx.timestamp || !payload.tx.expires_at) {
        throw new Error('MISSING_FIELD: timestamp or expires_at');
      }

      if (payload.tx.timestamp > now + 60) {
        throw new Error('FUTURE_TIMESTAMP');
      }

      if (payload.tx.expires_at <= payload.tx.timestamp) {
        throw new Error('INVALID_EXPIRY');
      }

      if (payload.tx.expires_at < now) {
        throw new Error('EXPIRED');
      }

      if (payload.tx.expires_at - payload.tx.timestamp > 600) {
        throw new Error('EXPIRY_WINDOW_TOO_LONG');
      }
    }

    // Security
    if (!payload.sec?.alg || !payload.sec?.kid ||
        !payload.sec?.hash || !payload.sec?.sig) {
      throw new Error('MISSING_FIELD: security fields');
    }

    if (payload.sec.alg !== 'ED25519') {
      throw new Error('UNKNOWN_ALGORITHM');
    }
  }

  async _fetchPublicKey(merchantId, keyId) {
    const cacheKey = `${merchantId}:${keyId}`;

    // Check cache
    if (this.publicKeyCache.has(cacheKey)) {
      const cached = this.publicKeyCache.get(cacheKey);

      // Validate still valid
      const now = new Date();
      if (now < cached.validUntil) {
        return cached.publicKey;
      }
    }

    // Fetch from registry
    const url = `${this.registryUrl}/keys/${encodeURIComponent(merchantId)}/${keyId}`;
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error('KEY_NOT_FOUND');
    }

    const keyInfo = await response.json();

    // Validate validity period
    const now = new Date();
    const validFrom = new Date(keyInfo.validFrom);
    const validUntil = new Date(keyInfo.validUntil);

    if (now < validFrom || now > validUntil) {
      throw new Error('KEY_EXPIRED');
    }

    const publicKey = Buffer.from(keyInfo.publicKey, 'base64url');

    // Cache
    this.publicKeyCache.set(cacheKey, {
      publicKey,
      validUntil
    });

    return publicKey;
  }

  async _verifySignature(payload, publicKey) {
    // Reconstruct core fields
    const coreFields = {
      v: payload.v,
      type: payload.type,
      merchant: payload.merchant,
      tx: payload.tx
    };

    // Canonicalize
    const canonical = canonicalize(coreFields);

    // Compute hash
    const computedHashBytes = createHash('sha256')
      .update(canonical, 'utf8')
      .digest();

    // Verify hash
    const payloadHashBytes = Buffer.from(payload.sec.hash, 'base64url');

    if (!timingSafeEqual(computedHashBytes, payloadHashBytes)) {
      throw new Error('HASH_MISMATCH');
    }

    // Verify signature
    const signatureBytes = Buffer.from(payload.sec.sig, 'base64url');

    const isValid = ed25519.verify(
      signatureBytes,
      computedHashBytes,
      publicKey
    );

    if (!isValid) {
      throw new Error('SIGNATURE_INVALID');
    }

    return true;
  }
}

// Usage
const verifier = new OSQRVerifier('https://registry.example.com');

try {
  const verified = await verifier.verify(scannedQRCode);

  console.log('✓ Payment verified');
  console.log('Merchant:', verified.merchant.name);
  console.log('Amount:', verified.transaction.amount, verified.merchant.currency);

  // Proceed with payment
} catch (error) {
  console.error('✗ Verification failed:', error.message);
  // Show error to user
}
```

---

## 4. Testing Your Implementation

### 4.1 Test Vectors

Use official test vectors from:
```
https://github.com/bestsocialdiary/opensecureqr/tree/main/test-vectors
```

### 4.2 Unit Tests

**Generator Tests**:
```javascript
describe('OSQR Generator', () => {
  test('generates valid dynamic OSQR', () => {
    const osqr = generator.generateDynamic(merchantInfo, txInfo);
    expect(osqr).toMatch(/^OSQR1:/);
  });

  test('signature verifies correctly', async () => {
    const osqr = generator.generateDynamic(merchantInfo, txInfo);
    const verified = await verifier.verify(osqr);
    expect(verified.verified).toBe(true);
  });

  test('includes correct expiry', () => {
    const osqr = generator.generateDynamic(merchantInfo, {
      ...txInfo,
      expiresIn: 120
    });
    const payload = parseOSQR(osqr);
    expect(payload.tx.expires_at - payload.tx.timestamp).toBe(120);
  });
});
```

**Verifier Tests**:
```javascript
describe('OSQR Verifier', () => {
  test('rejects tampered amount', async () => {
    let osqr = generator.generateDynamic(merchantInfo, txInfo);

    // Tamper with amount
    const payload = parseOSQR(osqr);
    payload.tx.amount = 9999;
    osqr = encodeOSQR(payload);

    await expect(verifier.verify(osqr)).rejects.toThrow('HASH_MISMATCH');
  });

  test('rejects expired QR', async () => {
    const osqr = generator.generateDynamic(merchantInfo, {
      ...txInfo,
      timestamp: Date.now() / 1000 - 200,
      expires_at: Date.now() / 1000 - 100
    });

    await expect(verifier.verify(osqr)).rejects.toThrow('EXPIRED');
  });

  test('rejects invalid signature', async () => {
    const osqr = generator.generateDynamic(merchantInfo, txInfo);
    const payload = parseOSQR(osqr);

    // Corrupt signature
    payload.sec.sig = 'invalid_signature_xxxxxxxxxxxxxxxxxxxxxxxxxxxx';
    const tamperedOSQR = encodeOSQR(payload);

    await expect(verifier.verify(tamperedOSQR)).rejects.toThrow();
  });
});
```

### 4.3 Integration Tests

Test complete flow from generation to verification.

### 4.4 Security Tests

- Tamper detection
- Replay prevention
- Invalid input handling
- Timing attack resistance

---

## 5. Language-Specific Examples

### 5.1 Python

```python
import nacl.signing
import nacl.encoding
import canonicaljson
import hashlib
import qrcode
import base64
import json
import time

class OSQRGenerator:
    def __init__(self, private_key_bytes, key_id):
        self.signing_key = nacl.signing.SigningKey(private_key_bytes)
        self.key_id = key_id

    def generate_dynamic(self, merchant_info, tx_info, metadata={}):
        payload = {
            'v': 1,
            'type': 'dynamic',
            'merchant': merchant_info,
            'tx': {
                'id': tx_info['id'],
                'amount': tx_info['amount'],
                'timestamp': int(time.time()),
                'expires_at': int(time.time()) + tx_info.get('expires_in', 60)
            },
            'meta': metadata
        }

        self._sign_payload(payload)
        return self._encode_payload(payload)

    def _sign_payload(self, payload):
        # Extract core fields
        core_fields = {
            'v': payload['v'],
            'type': payload['type'],
            'merchant': payload['merchant'],
            'tx': payload['tx']
        }

        # Canonicalize and hash
        canonical = canonicaljson.encode_canonical_json(core_fields)
        hash_bytes = hashlib.sha256(canonical).digest()

        # Sign
        signature = self.signing_key.sign(hash_bytes).signature

        # Add security object
        payload['sec'] = {
            'alg': 'ED25519',
            'kid': self.key_id,
            'hash': base64.urlsafe_b64encode(hash_bytes).decode().rstrip('='),
            'sig': base64.urlsafe_b64encode(signature).decode().rstrip('=')
        }

    def _encode_payload(self, payload):
        payload_json = json.dumps(payload, separators=(',', ':'))
        encoded = base64.urlsafe_b64encode(payload_json.encode()).decode().rstrip('=')
        return f'OSQR1:{encoded}'

    def generate_qr_image(self, osqr_string, filename):
        qr = qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_M)
        qr.add_data(osqr_string)
        qr.make()
        img = qr.make_image(fill_color="black", back_color="white")
        img.save(filename)

# Usage
signing_key = nacl.signing.SigningKey.generate()
generator = OSQRGenerator(signing_key._signing_key, 'key-2025-01')

osqr = generator.generate_dynamic(
    {
        'id': 'urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000',
        'name': 'WEBYMIND CAFE',
        'country': 'MU',
        'currency': 'MUR'
    },
    {
        'id': f'TX-{int(time.time())}',
        'amount': 250.50,
        'expires_in': 60
    },
    {
        'note': 'Latte + croissant'
    }
)

generator.generate_qr_image(osqr, 'payment.png')
print(f'Generated: {osqr}')
```

### 5.2 Go

```go
package osqr

import (
    "crypto/ed25519"
    "crypto/sha256"
    "encoding/base64"
    "encoding/json"
    "time"

    canjson "github.com/gibson042/canonicaljson-go"
    "github.com/skip2/go-qrcode"
)

type OSQRGenerator struct {
    privateKey ed25519.PrivateKey
    keyID      string
}

type Payload struct {
    V        int                    `json:"v"`
    Type     string                 `json:"type"`
    Merchant map[string]interface{} `json:"merchant"`
    Tx       map[string]interface{} `json:"tx"`
    Meta     map[string]interface{} `json:"meta,omitempty"`
    Sec      map[string]string      `json:"sec"`
}

func NewGenerator(privateKey ed25519.PrivateKey, keyID string) *OSQRGenerator {
    return &OSQRGenerator{
        privateKey: privateKey,
        keyID:      keyID,
    }
}

func (g *OSQRGenerator) GenerateDynamic(merchantInfo, txInfo, metadata map[string]interface{}) (string, error) {
    now := time.Now().Unix()

    payload := Payload{
        V:        1,
        Type:     "dynamic",
        Merchant: merchantInfo,
        Tx: map[string]interface{}{
            "id":         txInfo["id"],
            "amount":     txInfo["amount"],
            "timestamp":  now,
            "expires_at": now + int64(txInfo["expires_in"].(int)),
        },
        Meta: metadata,
    }

    if err := g.signPayload(&payload); err != nil {
        return "", err
    }

    return g.encodePayload(&payload)
}

func (g *OSQRGenerator) signPayload(payload *Payload) error {
    // Extract core fields
    coreFields := map[string]interface{}{
        "v":        payload.V,
        "type":     payload.Type,
        "merchant": payload.Merchant,
        "tx":       payload.Tx,
    }

    // Canonicalize
    canonical, err := canjson.Marshal(coreFields)
    if err != nil {
        return err
    }

    // Hash
    hash := sha256.Sum256(canonical)

    // Sign
    signature := ed25519.Sign(g.privateKey, hash[:])

    // Add security object
    payload.Sec = map[string]string{
        "alg":  "ED25519",
        "kid":  g.keyID,
        "hash": base64.RawURLEncoding.EncodeToString(hash[:]),
        "sig":  base64.RawURLEncoding.EncodeToString(signature),
    }

    return nil
}

func (g *OSQRGenerator) encodePayload(payload *Payload) (string, error) {
    payloadJSON, err := json.Marshal(payload)
    if err != nil {
        return "", err
    }

    encoded := base64.RawURLEncoding.EncodeToString(payloadJSON)
    return "OSQR1:" + encoded, nil
}

func (g *OSQRGenerator) GenerateQRImage(osqrString, filename string) error {
    return qrcode.WriteFile(osqrString, qrcode.Medium, 300, filename)
}

// Usage
func main() {
    _, privateKey, _ := ed25519.GenerateKey(nil)
    generator := NewGenerator(privateKey, "key-2025-01")

    osqr, _ := generator.GenerateDynamic(
        map[string]interface{}{
            "id":       "urn:osqr:merchant:uuid:550e8400-e29b-41d4-a716-446655440000",
            "name":     "WEBYMIND CAFE",
            "country":  "MU",
            "currency": "MUR",
        },
        map[string]interface{}{
            "id":         "TX-" + time.Now().Format("20060102150405"),
            "amount":     250.50,
            "expires_in": 60,
        },
        map[string]interface{}{
            "note": "Latte + croissant",
        },
    )

    generator.GenerateQRImage(osqr, "payment.png")
    fmt.Println("Generated:", osqr)
}
```

---

## 6. Common Pitfalls

### 6.1 Canonical JSON Issues

❌ **Wrong**: Using standard JSON.stringify
```javascript
const canonical = JSON.stringify(coreFields);
// Output: {"v":1,"type":"dynamic",...} - order not guaranteed!
```

✅ **Right**: Using canonical JSON library
```javascript
import canonicalize from 'canonicalize';
const canonical = canonicalize(coreFields);
// Output: {"merchant":{...},"tx":{...},"type":"dynamic","v":1}
```

### 6.2 Base64 vs Base64url

❌ **Wrong**: Using standard Base64
```javascript
const encoded = Buffer.from(data).toString('base64');
// Contains +, /, and = (invalid in QR URLs)
```

✅ **Right**: Using Base64url
```javascript
const encoded = Buffer.from(data).toString('base64url');
// Only A-Za-z0-9-_ (QR-safe)
```

### 6.3 Timestamp Units

❌ **Wrong**: Milliseconds
```javascript
timestamp: Date.now() // 1766563210000
```

✅ **Right**: Seconds (Unix epoch)
```javascript
timestamp: Math.floor(Date.now() / 1000) // 1766563210
```

### 6.4 Weak Random Number Generation

❌ **Wrong**: Math.random()
```javascript
const nonce = Math.random().toString();
```

✅ **Right**: Crypto-secure RNG
```javascript
import { randomBytes } from 'crypto';
const nonce = randomBytes(24);
```

### 6.5 Not Validating Expiry

❌ **Wrong**: Skipping expiry check
```javascript
if (payload.type === 'dynamic') {
  // Forgot to check expiry!
}
await processPayment(payload);
```

✅ **Right**: Always check expiry
```javascript
if (payload.type === 'dynamic') {
  const now = Math.floor(Date.now() / 1000);
  if (payload.tx.expires_at < now) {
    throw new Error('EXPIRED');
  }
}
```

### 6.6 Leaking Private Keys in Logs

❌ **Wrong**: Logging private key
```javascript
console.log('Signing with key:', privateKey);
```

✅ **Right**: Only log key ID
```javascript
logger.debug('Signing with key ID:', keyId);
```

---

## 7. Performance Optimization

### 7.1 Public Key Caching

```javascript
class PublicKeyCache {
  constructor(ttl = 86400) { // 24 hours
    this.cache = new Map();
    this.ttl = ttl * 1000;
  }

  set(merchantId, keyId, publicKey) {
    const key = `${merchantId}:${keyId}`;
    this.cache.set(key, {
      publicKey,
      expires: Date.now() + this.ttl
    });
  }

  get(merchantId, keyId) {
    const key = `${merchantId}:${keyId}`;
    const cached = this.cache.get(key);

    if (cached && cached.expires > Date.now()) {
      return cached.publicKey;
    }

    this.cache.delete(key);
    return null;
  }
}
```

### 7.2 Batch Verification

For verifying multiple QR codes:

```javascript
async function verifyBatch(osqrStrings) {
  const results = await Promise.allSettled(
    osqrStrings.map(osqr => verifier.verify(osqr))
  );

  return results.map((result, index) => ({
    osqr: osqrStrings[index],
    verified: result.status === 'fulfilled',
    error: result.status === 'rejected' ? result.reason : null
  }));
}
```

### 7.3 QR Code Size Optimization

Use higher error correction only when needed:

```javascript
// For clean displays (screens)
QRCode.toCanvas(canvas, osqrString, {
  errorCorrectionLevel: 'M', // Medium (15%)
  width: 300
});

// For print/damaged environments
QRCode.toCanvas(canvas, osqrString, {
  errorCorrectionLevel: 'H', // High (30%)
  width: 300
});
```

---

## 8. Migration Guide

### 8.1 From EMV QR to OSQR

**Step 1**: Maintain dual support

```javascript
function generatePaymentQR(merchantInfo, amount) {
  // Generate both formats
  const emvQR = generateEMVQR(merchantInfo, amount);
  const osqr = osqrGenerator.generateDynamic(merchantInfo, {
    id: generateTxId(),
    amount: amount,
    expiresIn: 60
  });

  return {
    emv: emvQR,
    osqr: osqr,
    preferred: 'osqr'
  };
}
```

**Step 2**: Track adoption

```javascript
// Log which format is used
analytics.track('qr_scanned', {
  format: isOSQR(scannedCode) ? 'osqr' : 'emv',
  merchant_id: merchantId
});
```

**Step 3**: Phase out EMV

After 90% OSQR adoption, deprecate EMV QR generation.

### 8.2 From Plain QR to OSQR

**Benefits**:
- Tamper-proof payments
- Merchant authentication
- Anti-replay protection

**Implementation**:
1. Generate key pair
2. Register public key
3. Replace QR generation with OSQR
4. Update wallet to verify signatures

---

## Appendix A: Registry Implementation

```javascript
// Simple public key registry API
app.post('/keys', authenticate, async (req, res) => {
  const { merchantId, keyId, publicKey, validFrom, validUntil } = req.body;

  // Verify merchant identity (KYC)
  await verifyMerchantIdentity(merchantId);

  // Store public key
  await db.publicKeys.insert({
    merchantId,
    keyId,
    publicKey,
    validFrom: new Date(validFrom),
    validUntil: new Date(validUntil),
    createdAt: new Date()
  });

  res.json({ success: true });
});

app.get('/keys/:merchantId/:keyId', async (req, res) => {
  const { merchantId, keyId } = req.params;

  const key = await db.publicKeys.findOne({
    merchantId,
    keyId,
    validFrom: { $lte: new Date() },
    validUntil: { $gte: new Date() }
  });

  if (!key) {
    return res.status(404).json({ error: 'Key not found' });
  }

  res.json({
    merchantId: key.merchantId,
    keyId: key.keyId,
    publicKey: key.publicKey,
    validFrom: key.validFrom.toISOString(),
    validUntil: key.validUntil.toISOString()
  });
});
```

---

**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
**Copyright**: © 2024 Abu Bokor Siddick

For questions and support: https://github.com/bestsocialdiary/opensecureqr/discussions
