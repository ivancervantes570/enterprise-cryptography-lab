# Lab 01 — SSH Public-Key Authentication

## Objective

Implement secure remote authentication using asymmetric
cryptography and eliminate password-based SSH authentication.

## Environment

| Component | Configuration |
|---|---|
| SSH Implementation | OpenSSH |
| Server | cryptoserver |
| Server IP | 192.168.77.10 |
| Client | cryptoclient |
| Client IP | 192.168.77.20 |
| Transport Protocol | TCP |
| Port | 22 |
| Client Authentication Algorithm | Ed25519 |

## Cryptographic Principles

SSH combines multiple cryptographic mechanisms:

- Asymmetric cryptography for authentication.
- Key exchange for establishing shared session secrets.
- Symmetric encryption for confidentiality.
- Integrity protection for transmitted data.

The client proves possession of its private key by
generating a digital signature. The server verifies
the signature using the authorized public key.

The private key is never transmitted to the server.

## Implementation

### Firewall Configuration

Configured UFW to restrict incoming SSH connections
to the dedicated laboratory network.

![Firewall rules](../screenshots/ssh/01-firewall-rules.png)

### OpenSSH Deployment

Installed OpenSSH Server and verified that TCP port 22
was listening for incoming connections.

![SSH listener](../screenshots/ssh/02-ssh-listening.png)

### Asymmetric Key Generation

Generated an Ed25519 key pair on cryptoclient.

    ssh-keygen -t ed25519 -C "cryptolab-client"

The private key was retained exclusively on the client.
The public key was installed on the server using:

    ssh-copy-id -i ~/.ssh/id_ed25519.pub ivanc570@192.168.77.10

![Key pair verification](../screenshots/ssh/03-key-generation.png)

### Host Identity Verification

Compared the server's SSH host key fingerprint against
the fingerprint presented during initial connection.

The trusted host key was retained in known_hosts.

### SSH Agent

Used ssh-agent to provide access to the unlocked private
key without repeatedly entering its passphrase.

### Server Hardening

Configured OpenSSH to permit public-key authentication
while disabling password authentication, keyboard-interactive
authentication and direct root login.

![Effective settings](../screenshots/ssh/05-ssh-hardening.png)

## Testing and Validation

| Test | Expected Result | Actual Result |
|---|---|---|
| Authorized public key | Authentication successful | TBD |
| Noninteractive SSH login | Successful remote command | TBD |
| Password-only authentication | Access denied | TBD |
| Root login configuration | Disabled | TBD |
| Authentication logging | Events recorded | TBD |

### Public-Key Authentication

![Public-key authentication](../screenshots/ssh/04-publickey-authentication.png)

### Successful Remote Login

![Successful login](../screenshots/ssh/06-successful-login.png)

### Password Authentication Rejection

![Password rejection](../screenshots/ssh/07-password-rejected.png)

### Server Authentication Logs

![Authentication logs](../screenshots/ssh/08-authentication-logs.png)

## Security Evaluation

Public-key authentication reduces exposure to password
guessing attacks against the SSH service.

The private key must remain protected because possession
of an accessible authorized private key can enable
authentication to the server.

Restricting SSH traffic to the laboratory interface
further reduces unnecessary service exposure.

## Troubleshooting

[Document any problems encountered and their resolutions.]

## Lessons Learned

- The difference between host authentication and user
  authentication.
- The distinction between public and private keys.
- The purpose of known_hosts and authorized_keys.
- How ssh-agent supports passphrase-protected keys.
- The importance of testing both successful and rejected
  authentication attempts.

## Configuration Files

- [SSH configuration](../configs/ssh/00-cryptolab.conf)
- [Firewall rules](../configs/firewall/ssh-rules.txt)
