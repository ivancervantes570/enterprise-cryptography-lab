# Lab 02 — Public Key Infrastructure

## Objective

Establish an internal Certificate Authority capable of
issuing and signing X.509 certificates for lab services.

## Environment

| Component | Configuration |
|---|---|
| CA Host | cryptoserver |
| Cryptographic Toolkit | OpenSSL |
| CA Architecture | Single-tier root CA |
| Key Algorithm | RSA |
| Key Size | 4096 bits |
| Private Key Encryption | AES-256-CBC |
| Signature Hash | SHA-256 |
| Certificate Standard | X.509 v3 |
| Root Validity | 3650 days |

## Cryptographic Principles

A certificate authority associates public keys with
identities through digitally signed certificates.

Clients establish trust in issued certificates by
validating their signatures and certificate chains
against a trusted root certificate.

## Root CA Implementation

### Private Key Generation

Generated a 4096-bit RSA private key protected by
AES-256-CBC encryption and a passphrase.

Restricted filesystem permissions to prevent
unauthorized access.

![Private key validation](../screenshots/pki/01-root-key-validation.png)

### Root Certificate Generation

Generated a self-signed X.509 root certificate
using the CA private key and a custom OpenSSL
configuration.

![Root certificate identity](../screenshots/pki/02-root-certificate-identity.png)

### Certificate Extensions

Configured Basic Constraints and Key Usage to
identify the certificate as a certificate authority
authorized to sign certificates and revocation lists.

![Root certificate extensions](../screenshots/pki/03-root-certificate-extensions.png)

## Testing and Validation

| Test | Expected Result | Actual Result |
|---|---|---|
| RSA key validation | Valid | TBD |
| Private key permissions | Owner read/write only | TBD |
| Root subject and issuer | Matching | TBD |
| Basic Constraints | CA:TRUE | TBD |
| Key Usage | Certificate Sign, CRL Sign | TBD |
| Root signature verification | OK | TBD |

![Root signature verification](../screenshots/pki/04-root-certificate-verification.png)

## Security Considerations

The root CA private key remains confidential and
is not included in version control.

This educational implementation uses a single-tier
CA architecture. A production deployment would
typically separate the offline root CA from issuing
intermediate certificate authorities.

## Configuration Files

- [Root CA configuration](../configs/pki/root-ca.cnf)

## Course References

CPSC 352 — Key Distribution, Public Key Authenticity,
and Identity-Based Cryptography.

- Slides 64–68: Public-key certificates
- Slides 69–83: X.509 certificates
- Slides 88–92: Certificate generation
- Slides 93–101: Certificate chains
- Slide 107: Public Key Infrastructure
