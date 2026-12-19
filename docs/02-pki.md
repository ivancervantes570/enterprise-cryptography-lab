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

## Server Certificate Issuance

### Apache Private Key

Generated a dedicated 3072-bit RSA private key for Apache.

The service key is separate from the root CA signing key
and is protected using restrictive filesystem permissions.

![Apache key validation](../screenshots/pki/05-apache-key-validation.png)

### Certificate Signing Request

Generated and verified a CSR containing Apache's public
key and server identity.

![CSR validation](../screenshots/pki/06-apache-csr-validation.png)

### Certificate Signing

Used the internal root CA to sign the Apache certificate
with a validity period of 365 days.

![Certificate identity](../screenshots/pki/07-apache-certificate-identity.png)

### Certificate Extensions

Configured the certificate for TLS server authentication
and defined the following Subject Alternative Names:

- DNS: apache.cpsc352.test
- IP: 192.168.77.10

![Certificate extensions](../screenshots/pki/08-apache-certificate-extensions.png)

## Server Certificate Security Testing

| Test | Expected Result | Actual Result |
|---|---|---|
| CSR signature verification | Successful | TBD |
| Trusted certificate chain | Accepted | TBD |
| Missing trusted CA | Rejected | TBD |
| Hostname mismatch | Rejected | TBD |
| Independent client verification | Accepted | TBD |

### Trusted Certificate Chain

![Trusted certificate](../screenshots/pki/09-trusted-certificate-validation.png)

### Untrusted Certificate Rejection

![Untrusted certificate](../screenshots/pki/10-untrusted-certificate-rejected.png)

### Hostname Mismatch

![Hostname mismatch](../screenshots/pki/11-hostname-mismatch-rejected.png)

### Independent Client Validation

Transferred the public root and server certificates
to cryptoclient using SCP over the authenticated SSH
connection established in Lab 01.

Verified the root certificate fingerprint and tested
certificate validation independently of the issuing server.

![Client validation](../screenshots/pki/12-client-certificate-validation.png)

## Security Considerations

The root CA private key remains confidential and
is not included in version control.

This educational implementation uses a single-tier
CA architecture. A production deployment would
typically separate the offline root CA from issuing
intermediate certificate authorities.

## Configuration Files

- [Root CA configuration](../configs/pki/root-ca.cnf)
- [Apache certificate configuration](../configs/pki/apache.cnf)

## Course References

CPSC 352 — Key Distribution, Public Key Authenticity,
and Identity-Based Cryptography.

- Slides 64–68: Public-key certificates
- Slides 69–83: X.509 certificates
- Slides 88–92: Certificate generation
- Slides 93–101: Certificate chains
- Slide 107: Public Key Infrastructure
