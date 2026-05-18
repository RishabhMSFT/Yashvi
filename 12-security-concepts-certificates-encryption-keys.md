# Security Concepts: Certificates, Encryption, Keys

## Overview

Security in B2BI is mainly about trusting the right partner, protecting data, and proving authenticity. Certificates, encryption, and keys are the core building blocks.

## Why security matters

B2BI commonly moves sensitive business data such as invoices, purchase orders, shipping notices, pricing, and customer information. Security failures can expose data, break partner trust, or stop the integration entirely.

## Diagram

```mermaid
flowchart LR
	A[Issuer] --> B[Certificate]
	B --> C[Public Key]
	D[Private Key Holder] --> E[Sign or Decrypt]
	C --> F[Encrypt or Verify]
	B --> G[Trust Chain]
```

## Core concepts

- Public key: shared openly and used for encryption or verification.
- Private key: kept secret and used for decryption or signing.
- Certificate: binds a public key to an identity.
- Trust chain: proves the certificate came from a trusted issuer.
- Encryption: protects data from being read by unauthorized parties.
- Digital signature: proves data origin and detects tampering.

## How the pieces fit together

A certificate binds an identity to a public key. The private key stays secret and is used to decrypt or sign data. Encryption protects confidentiality. Signing protects integrity and authenticity. Trust chains tell the system whether the certificate can be accepted. In real projects, partners may require one or more of these controls at the same time.

## Security by protocol

- SFTP: protects transport with SSH and may use SSH keys.
- FTPS: protects transport with TLS certificates.
- HTTPS: protects transport with TLS and may also use client certificates or tokens.

## Operational lifecycle

1. Create or receive certificates and keys.
2. Import them into the correct keystore or trust store.
3. Assign them to the right adapter, partner, or process.
4. Test handshake, signing, or encryption behavior.
5. Monitor expiry dates and renew before downtime.

## Troubleshooting guide

- Certificate expired: replace it and update the trust chain.
- Handshake failure: check algorithm compatibility and trust.
- Signature verification failed: check the sender’s certificate and payload integrity.
- Decryption failed: verify the correct private key and password.

## What beginners should understand

- Transport security protects data while moving between systems.
- Payload security protects the message content itself.
- Authentication answers "who are you?"
- Encryption answers "can someone read this?"
- Signing answers "was it altered and who sent it?"

## Hands-on goals

- Distinguish certificate roles in HTTPS, SFTP, and FTPS.
- Explain what happens when trust is missing or expired.
- Describe how keys are stored and protected operationally.

## Quiz

1. What is the difference between a certificate and a private key?
2. How do encryption and signing differ?
3. Why is certificate renewal operationally important?

## Quiz answers

1. A certificate is a public identity document that contains or references a public key, while the private key is the secret key used for signing or decryption.
2. Encryption keeps data confidential, while signing proves who sent the data and whether it was changed.
3. Because expired certificates can break communication, stop deliveries, and create production outages.

## Common mistakes

- Mixing up encryption and signing.
- Using expired certificates or weak trust management.
- Not documenting certificate ownership and renewal dates.

## Checkpoint

You should be able to explain the difference between identity, confidentiality, and integrity.