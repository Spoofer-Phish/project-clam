# Clam - Algorithms and technical choices

Clam uses established cryptographic algorithms and maintained libraries within its own encrypted container format. This document describes the technical design and the purpose of each technology. Exact encodings, key derivation contexts, parameter limits and test vectors remain part of the detailed implementation specification; the design is not an audited cryptographic protocol.

## 1. Cryptography

| Technology              | Purpose                                       | Rust library                       |
| ----------------------- | --------------------------------------------- | ---------------------------------- |
| Argon2id                | Derive a key from a master password           | `argon2`                           |
| XChaCha20-Poly1305      | Authenticated encryption                      | `chacha20poly1305`                 |
| HKDF-SHA-256            | Derive separate keys for different purposes   | `hkdf`, `sha2`                     |
| Operating-system CSPRNG | Generate keys, salts, nonces and passwords    | `getrandom`, `rand`                |
| Envelope encryption     | Separate vault data encryption from unlocking | Composition of reviewed primitives |

### Argon2id - password-based key derivation

A human password is usually not random enough to be an encryption key. Clam uses Argon2id to transform it into key material while deliberately consuming time and memory, making offline password guessing more expensive. A fresh random salt prevents reuse of precomputed results between vaults.

Argon2id is standardized in [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html). The KDF parameters are selected according to performance on supported computers and bounded before processing untrusted files. Plain SHA-256 is not a substitute for password derivation.

### XChaCha20-Poly1305 - encryption and integrity

ChaCha20 encrypts data, while Poly1305 authenticates it. Their combination provides authenticated encryption with associated data (AEAD): a record's plaintext is accepted only when decryption with the correct key and integrity verification succeed.

XChaCha20 uses a 256-bit key and a 192-bit nonce, making securely generated random nonces convenient. Clam's design requires a fresh nonce for each encryption under a key. Associated data binds records to their vault and relevant structural metadata. See the [RustCrypto implementation](https://docs.rs/chacha20poly1305/).

### HKDF-SHA-256 and envelope encryption - key management

Clam's key hierarchy uses a random vault key instead of directly encrypting all records with a password-derived key. A key-encryption key is derived from the required authentication factors and protects the vault key using authenticated encryption. HKDF derives separate keys for records, metadata and other purposes using distinct context labels.

This separation allows master-password changes without necessarily re-encrypting every record. Compromise of the vault key itself requires key rotation and data re-encryption. Old backups retain their original protection. HKDF is defined in [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869.html); the exact factor-combination construction remains subject to review.

### Secure randomness and memory handling

Clam relies on the operating system's cryptographically secure random number generator for keys, salts, nonces and generated passwords. Password character selection uses unbiased sampling. Libraries such as `secrecy` and `zeroize` reduce exposure of secrets in process memory; they cannot guarantee that all copies, swap or WebView memory are erased. Passwords and keys are excluded from application logs.

## 2. Authentication methods

| Method                | Technical approach                                                           |
| --------------------- | ---------------------------------------------------------------------------- |
| Master password       | Derivation of key material using Argon2id                                    |
| Key file              | A `.clmk` file containing a random 256-bit secret                            |
| Physical security key | FIDO2 CTAP `hmac-secret` with compatible authenticators                      |
| Multiple factors      | Derivation of a wrapping key that requires every factor selected by the user |

A key file is a secret, not an ordinary configuration file. Storing it separately from the vault reduces the risk of both files being stolen together. Hardware authentication contributes cryptographic secret material to unlocking the vault rather than merely performing a software-only login check. A compatible FIDO2 authenticator derives credential-specific secret material through the `hmac-secret` extension. [libfido2](https://developers.yubico.com/libfido2/) and its Rust bindings provide an option for native device communication; PIN, user-presence and device compatibility requirements depend on actual hardware testing.

The key-slot design supports alternative unlocking methods through separately wrapped copies of the vault key. Required factors within a slot act as AND; usable alternative slots act as OR. A password-only slot is incompatible with a policy that requires hardware-key protection. Optional recovery access weakens the required-factor policy if an attacker obtains its secret.

## 3. Data format and recovery

| Technique                   | Purpose                                        | Library or implementation             |
| --------------------------- | ---------------------------------------------- | ------------------------------------- |
| CBOR                        | Compact serialization of structured entry data | `serde`, `ciborium`                   |
| Record framing and AEAD     | Locate and independently authenticate entries  | Rust core and crypto crate            |
| Authenticated manifest      | Detect incomplete or rearranged vault contents | Rust core and crypto crate            |
| Atomic file replacement     | Reduce loss on interrupted saves               | `tempfile` and platform-specific APIs |
| Reed-Solomon erasure coding | Optional future redundancy for damaged data    | `reed-solomon-erasure`                |

CBOR is a binary representation of structured data described in [RFC 8949](https://www.rfc-editor.org/rfc/rfc8949.html). It is serialization, not encryption. Clam's versioned `.clmv` container holds encrypted CBOR records and minimal public framing.

The recovery process attempts to unlock surviving key metadata, locate candidate records, enforce safe parsing limits and verify each record's authentication tag. It writes only authenticated records into a new encrypted vault, preserving the original file and its integrity checks. Recovered records may be incomplete or from older generations, a limitation reflected in recovery reports.

Reed-Solomon coding is an optional extension to the recovery system. Redundant shards of ciphertext allow known missing or damaged shards to be reconstructed up to the redundancy limit. Reconstructed data must still pass authentication. Independent records, redundant key metadata and encrypted backups form the baseline recovery design.

## 4. Optional password utilities

- `zxcvbn`: estimates password strength using patterns and common passwords; it does not provide a precise guarantee of entropy.
- `totp-rs`: generates local TOTP codes using the standardized algorithm in [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238.html). Keeping passwords and TOTP seeds together concentrates risk.
- `csv` and `serde_json`: exchange data with other password managers. Plaintext exports require an explicit warning; native backups remain encrypted.
