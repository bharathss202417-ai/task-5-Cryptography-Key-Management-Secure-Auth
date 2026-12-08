# Cryptography, Key Management & Secure Auth Toolkit

A Node.js cryptographic utility library, runnable demonstration, test suite, and security documentation covering modern symmetric encryption, asymmetric digital signatures, message authentication, password hashing, and zero-downtime key rotation.

## Features

- **AES-256-GCM Authenticated Encryption (`src/aesGcm.js`)**
  - 256-bit key generation (`crypto.randomBytes(32)`)
  - Fresh cryptographically random 96-bit (12-byte) IV per encryption
  - 128-bit authentication tag and Additional Authenticated Data (AAD) support
  - Automatic tamper detection on ciphertext, IV, tag, or AAD
- **RSA-2048+ Key Pairs & Digital Signatures (`src/rsaSignatures.js`)**
  - RSA >= 2048-bit SPKI/PKCS#8 PEM generation (with optional `aes-256-cbc` private key passphrase encryption)
  - Digital signing and verification using RSA-PSS (SHA-256, default) or RSASSA-PKCS1-v1_5
- **HMAC Hashing & Constant-Time Verification (`src/hmac.js`)**
  - Cryptographically random >= 256-bit HMAC key generation
  - HMAC-SHA256 / SHA-384 / SHA-512 computation
  - Timing-safe MAC verification using `crypto.timingSafeEqual`
- **bcrypt Password Hashing (`src/passwordHash.js`)**
  - Automatic per-password salting + configurable work factor (default `12`, minimum `10`)
  - Explicit enforcement of bcrypt's 72-byte input boundary (preventing silent truncation)
  - `needsRehash()` helper for seamless work-factor upgrades on login
- **Versioned Key Ring & Rotation (`src/keyManager.js`)**
  - Zero-downtime rotation (`active` -> `decrypt-only` -> `retired`)
  - `keyId` bound into AES-GCM AAD to prevent key-confusion or metadata tampering
  - Background re-encryption helper (`reEncrypt`) and memory zeroing (`Buffer.fill(0)`)
- **Security Documentation (`docs/KEY_MANAGEMENT_AND_ROTATION.md`)**
  - Secret storage, KMS/HSM envelope encryption, rotation cadences, grace windows, and compromise response

## Project Structure

```text
.
├── docs/
│   └── KEY_MANAGEMENT_AND_ROTATION.md
├── examples/
│   └── demo.js
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── src/
│   ├── aesGcm.js
│   ├── hmac.js
│   ├── index.js
│   ├── keyManager.js
│   ├── passwordHash.js
│   ├── rsaSignatures.js
│   └── server.js
├── test/
│   ├── crypto.test.js
│   └── server.test.js
├── .gitignore
└── package.json
```

## Quick Start

### Prerequisites
- Node.js `>= 20.0.0` (verified on Node.js `v24.12.0`)

### Install Dependencies
```bash
npm install
```

### Launch the Interactive Web GUI
```bash
npm start
```
Then open `http://127.0.0.1:3000` in your browser to interactively test AES-256-GCM encryption/tamper detection, RSA-2048+ signing/verification, HMAC-SHA256/512, bcrypt hashing, and `KeyRing` rotation.

### Run the Test Suite
```bash
npm test
```

### Run the CLI Demo
```bash
npm run demo
```

## Usage Examples

### AES-256-GCM
```js
import { generateAesKey, encryptAesGcm, decryptAesGcmText } from './src/index.js';

const key = generateAesKey();
const envelope = encryptAesGcm('sensitive payload', key, { aad: 'tenant:acme' });
const plaintext = decryptAesGcmText(envelope, key, { aad: 'tenant:acme' });
```

### RSA-2048 Digital Signatures
```js
import { generateRsaKeyPair, signData, verifySignature } from './src/index.js';

const { publicKey, privateKey } = generateRsaKeyPair({ modulusLength: 2048 });
const signature = signData('contract v1', privateKey);
const isValid = verifySignature('contract v1', signature, publicKey);
```

### HMAC-SHA256
```js
import { generateHmacKey, computeHmac, verifyHmac } from './src/index.js';

const key = generateHmacKey();
const mac = computeHmac('webhook-payload', key);
const isValid = verifyHmac('webhook-payload', mac, key);
```

### bcrypt Password Hashing
```js
import { hashPassword, verifyPassword, needsRehash } from './src/index.js';

const hash = await hashPassword('Correct-Horse-Battery-Staple!', 12);
const matches = await verifyPassword('Correct-Horse-Battery-Staple!', hash);
const upgradeRequired = needsRehash(hash, 13);
```

## Security Notes
See [Key Management & Rotation Best Practices](docs/KEY_MANAGEMENT_AND_ROTATION.md) for production deployment, KMS/HSM integration, secret storage, and rotation procedures.
