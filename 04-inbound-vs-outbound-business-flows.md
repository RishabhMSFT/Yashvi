# Inbound vs Outbound Business Flows

## Overview

Business flows in B2BI usually fall into two categories: inbound and outbound. The direction affects how documents are received, validated, transformed, and delivered.

## Diagram

```mermaid
flowchart LR
	A[External Partner] -->|Inbound| B[B2BI]
	B --> C[Validate]
	C --> D[Translate / Route]
	D --> E[Internal System]
	F[Internal System] -->|Outbound| G[B2BI]
	G --> H[Package / Encrypt]
	H --> I[External Partner]
```

## Inbound flow

Inbound means a partner or external system sends a document into B2BI.

Typical steps:

1. Receive the document.
2. Authenticate and validate the sender.
3. Check document structure and business rules.
4. Translate or split if needed.
5. Route to an internal system, mailbox, or downstream partner.
6. Generate acknowledgments or error notifications.

## Detailed inbound example

A supplier sends a purchase order to a retailer through SFTP. B2BI receives the file, checks the partner identity, validates that the document conforms to the expected format, and determines whether the file belongs to a known trading partner. If the document is valid, it may be translated into the internal ERP format and routed to an internal queue or application. If the document is invalid, B2BI may generate an error report or acknowledgment and stop the flow before it reaches the business system.

## Outbound flow

Outbound means an internal system creates a document that B2BI sends to an external partner.

Typical steps:

1. Receive the internal document.
2. Validate required fields and business conditions.
3. Transform into the partner’s required format.
4. Package the document with the correct envelope.
5. Deliver through the configured protocol.
6. Capture response, status, or retry information.

## Detailed outbound example

An internal ERP system creates a shipment notice and sends it to B2BI. The platform validates the internal payload, applies partner-specific rules, converts the message to the partner’s requested standard, and packages it with the correct envelope and security settings. The outbound adapter then sends the message to the partner through the required protocol. If the partner rejects the file or the transfer fails, the platform logs the event and may retry depending on the configuration.

## Error handling difference

- Inbound errors often start with bad partner input, missing files, invalid structure, or authentication problems.
- Outbound errors often start with bad internal data, mapping issues, endpoint failures, or delivery rejections.

Both directions need retry logic, logging, and a clear owner for resolution.

## Troubleshooting approach

When a flow fails, first ask whether the failure happened at transport time, validation time, translation time, or delivery time. That one distinction usually narrows the search area much faster than reading logs blindly.

## Key differences

- Inbound often starts with external uncertainty and stricter validation.
- Outbound often starts with an internal business event and ends with partner-specific packaging.
- Acknowledgment handling can differ by direction and protocol.

## Hands-on goals

- Trace one sample purchase order from receive to delivery.
- Identify the validation points in both directions.
- Compare where errors are likely to occur in each flow.

## Quiz

1. What is the main difference between inbound and outbound flows?
2. Where does validation usually happen in each flow?
3. Why are acknowledgments important in document exchange?

## Quiz answers

1. Inbound brings a document into B2BI from an external source, while outbound sends a document from an internal source to an external partner.
2. Inbound validation happens after receipt from the partner and before internal routing. Outbound validation happens after internal document creation and before delivery.
3. They confirm receipt, report errors, and help both sides prove that the transaction happened as expected.

## Common mistakes

- Mixing transport failure with business validation failure.
- Forgetting to define retry and alert handling.
- Treating inbound and outbound partner setup the same way.

## Checkpoint

You should be able to sketch the end-to-end path for both directions without notes.