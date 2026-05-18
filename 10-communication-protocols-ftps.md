# Communication Protocols: FTP/S

## Overview

FTP/S, often written as FTPS, is FTP secured with TLS/SSL. It is used in environments where FTP compatibility is needed but transport encryption is required.

## Why FTPS exists

Some partners already use FTP tooling and infrastructure, so FTPS adds encryption without forcing a full protocol change. This can be useful when partner systems are legacy-heavy, but it also increases setup complexity.

## Diagram

```mermaid
sequenceDiagram
	participant C as Client
	participant F as FTPS Server
	C->>F: Connect and negotiate TLS
	C->>F: Authenticate
	C->>F: Transfer files
	F-->>C: Transfer status
```

## Key characteristics

- Adds encryption to FTP using TLS.
- Can operate in explicit or implicit security modes depending on the setup.
- May be more complex to configure through firewalls than SFTP.

## What beginners should know

- FTPS is not the same as SFTP.
- Secure channel negotiation and certificate handling matter.
- Passive and active mode settings can affect connectivity.

## Typical use cases

- Legacy partner environments that already rely on FTP patterns.
- Secure replacement for older plain FTP connections.

## End-to-end flow

1. The client connects to the FTPS server.
2. TLS negotiation starts and certificates are exchanged.
3. Authentication happens using the configured login method.
4. File transfer occurs over the encrypted channel.
5. B2BI receives or sends the file and records the transfer result.

## Configuration points

- Explicit or implicit FTPS mode.
- Certificate trust and server identity.
- Passive or active data channel settings.
- Firewall rules and port ranges.
- Authentication credentials and expiry management.

## Troubleshooting guide

- TLS handshake fails: check certificates, trust chain, and TLS settings.
- Login fails: check credentials and account permissions.
- Transfer hangs: check passive ports, firewall rules, and timeout settings.
- Files transfer but are not processed: check downstream B2BI configuration.

## Hands-on goals

- Compare FTPS and SFTP in terms of security and operations.
- Identify why certificate configuration is necessary.
- Explain why firewall and port configuration can be tricky.

## Quiz

1. What is the main security mechanism used by FTPS?
2. Why is FTPS often harder to configure than SFTP?
3. What kinds of network settings can affect FTPS connectivity?

## Quiz answers

1. FTPS uses TLS/SSL to encrypt the FTP session.
2. Because it has more moving parts, including TLS negotiation, firewall-sensitive data channels, and mode differences.
3. Passive ports, active mode rules, firewalls, proxy behavior, and TLS certificate trust can all affect connectivity.

## Common mistakes

- Assuming FTPS and SFTP have the same network behavior.
- Misconfiguring passive ports or TLS settings.
- Leaving certificate trust issues unresolved until production.

## Checkpoint

You should be able to state when FTPS is used and what makes it harder to support than SFTP.