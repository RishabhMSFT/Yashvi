# Communication Protocols: SFTP

## Overview

SFTP is a secure file transfer protocol that runs over SSH. In B2BI, it is commonly used for exchanging files with partners in a secure, automated, and repeatable way.

## Why SFTP is important

SFTP is one of the most common ways B2BI exchanges batch files. It is simple for partners to understand, reliable for automated jobs, and secure enough for most file-based business exchanges when configured correctly.

## Diagram

```mermaid
sequenceDiagram
	participant P as Partner
	participant S as B2BI SFTP Adapter
	participant F as File Store
	P->>S: Authenticate with SSH key or password
	P->>S: Upload file
	S->>F: Store file and metadata
	S-->>P: Success or error response
```

## Key characteristics

- Uses SSH for authentication and encryption.
- Supports file upload, download, rename, and directory operations.
- Often preferred when partners exchange batch files.

## What beginners should know

- SFTP is not FTP with extra encryption; it is a different protocol over SSH.
- Authentication can use passwords or keys, but key-based authentication is usually preferred for automation.
- File naming, directory structure, and permissions are operationally important.

## Typical use cases

- Batch document exchange.
- Partner mailbox delivery.
- Scheduled inbound pickup or outbound drop-off.

## End-to-end flow

1. The partner uploads a file to the server.
2. B2BI authenticates with a password or SSH key.
3. The adapter checks the folder and file naming rules.
4. The file is copied or moved into the platform processing area.
5. The business process validates the document and routes it onward.
6. The platform archives the file and records the outcome.

## Configuration points

- Hostname and port.
- Authentication method.
- Known host or host key validation.
- Source and destination directories.
- File permissions and rename strategy.
- Retry behavior and timeout settings.

## Troubleshooting guide

- Connection fails: check host, port, network, and SSH authentication.
- Authentication fails: check key format, permissions, and passphrase.
- File does not appear: check folder path, file permissions, and naming rules.
- File appears but is not processed: check business process triggers and polling configuration.

## Hands-on goals

- Explain how a file reaches the partner through SFTP.
- List the security controls used in an SFTP setup.
- Describe what should be monitored for failed transfers.

## Quiz

1. Why is SFTP preferred over plain FTP?
2. What is the role of host key validation?
3. What are two things you would monitor during file transfer failures?

## Quiz answers

1. Because SFTP encrypts the connection and supports secure authentication over SSH.
2. It ensures the client is connecting to the expected server and helps prevent man-in-the-middle attacks.
3. You should monitor authentication failures, connection errors, file pickup delays, directory permissions, and transfer retries.

## Common mistakes

- Confusing access permissions with business authorization.
- Forgetting host key validation.
- Not planning for retry and duplicate detection.

## Checkpoint

You should be able to explain why SFTP is widely used in B2BI integrations.