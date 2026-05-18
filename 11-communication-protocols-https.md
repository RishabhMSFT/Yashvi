# Communication Protocols: HTTP/S

## Overview

HTTP/S is the secure version of HTTP using TLS encryption. In B2BI, it is often used for APIs, web services, callbacks, and document exchange endpoints.

## Why HTTPS matters

HTTPS is the usual choice when B2BI communicates with services instead of files. It is useful for synchronous requests, real-time responses, and partner APIs that expect structured calls rather than batch transfers.

## Diagram

```mermaid
sequenceDiagram
	participant A as API Client
	participant B as B2BI HTTPS Endpoint
	A->>B: HTTPS request
	B->>A: Status code and payload
```

## Key characteristics

- Supports request and response patterns.
- Works well for synchronous integrations and API-driven flows.
- Uses TLS certificates for encryption and server identity.

## What beginners should know

- HTTP is a transport pattern, not a business format.
- HTTPS protects data in transit but does not automatically validate business content.
- Request methods, status codes, headers, and authentication tokens matter.

## Typical use cases

- REST or SOAP service calls.
- Partner upload or download endpoints.
- Event-driven or near-real-time integration.

## End-to-end flow

1. The client opens a secure HTTPS connection.
2. TLS verifies the server identity and negotiates encryption.
3. The request is sent with headers, authentication, and payload.
4. B2BI validates the request and executes the business logic.
5. The service returns a status code and response body.
6. The caller decides whether to retry, log, or continue.

## Configuration points

- TLS certificates and trust chain.
- HTTP method, path, and headers.
- Authentication type such as basic auth, token, or mutual TLS.
- Timeouts, retries, and payload limits.
- Response handling and error mapping.

## Troubleshooting guide

- TLS error: check certificates and trust.
- 4xx response: check request data, authentication, and endpoint path.
- 5xx response: check server logs, runtime exceptions, and backend dependencies.
- Slow response: check network latency, application processing, and downstream calls.

## Hands-on goals

- Explain how an HTTPS call differs from a file transfer.
- Recognize the role of certificates and trust chains.
- Describe how response codes affect business flow decisions.

## Quiz

1. Why is HTTPS useful for service-based integrations?
2. What does HTTPS protect, and what does it not protect by itself?
3. How do HTTP status codes influence business flow logic?

## Quiz answers

1. Because it supports secure, request-response communication for APIs and web services.
2. It protects the data in transit, but it does not automatically guarantee the message is business-valid.
3. They tell the flow whether the request succeeded, failed due to the client, failed due to the server, or should be retried.

## Common mistakes

- Treating HTTPS security as enough without business-level validation.
- Ignoring timeouts, retries, and payload size limits.
- Failing to separate transport failures from application failures.

## Checkpoint

You should be able to explain why HTTPS is a good fit for service-based integrations.