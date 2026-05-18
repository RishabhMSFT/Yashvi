# B2BI Architecture Overview: Components, Adapters, DB

## Architecture view

B2BI is usually organized into application services, adapters, file or protocol listeners, and a database that stores configuration and runtime state.

## Diagram

```mermaid
flowchart LR
	A[Partner or System] --> B[Adapter]
	B --> C[Runtime Node]
	C --> D[Business Process Logic]
	D --> E[Translation / Routing]
	E --> F[Destination]
	C <--> G[(Database)]
	C --> H[Logs / Monitoring]
```

## Main building blocks

- Application server or runtime node: executes business processes and platform services.
- Database: stores metadata, partner configuration, document state, and audit information.
- Adapters: connect B2BI to protocols and external systems such as SFTP, HTTP/S, and FTP/S.
- Translation and processing services: interpret and route data.
- Logs and monitoring: provide visibility into processing and failures.

## Detailed architecture explanation

The architecture is easiest to understand if you split it into three layers.

### 1. Connectivity layer

This layer handles communication with the outside world. It includes SFTP, FTPS, HTTPS, and any other protocol adapter. Its job is to receive or deliver documents securely and reliably.

### 2. Processing layer

This layer performs routing, validation, translation, and orchestration. It decides what to do with the document after it arrives and before it leaves. Business process logic lives here.

### 3. Persistence and control layer

This layer stores configuration, partner definitions, execution state, and audit data. If a process crashes or a node fails over, the control layer helps B2BI continue without losing track of what already happened.

## What happens to a document

When a document enters the system, the adapter identifies the transport protocol and hands the payload to the runtime. The runtime may consult the database to determine which partner sent the document, which process definition should run, and which routing rule applies. After processing, state is persisted so support teams can trace what happened.

## Example architecture path

For an inbound SFTP purchase order, the path may look like this: partner SFTP server -> B2BI SFTP adapter -> runtime node -> validation process -> translation engine -> internal ERP delivery -> database state update -> logs and audit trail.

## Performance implications

Each layer can be a bottleneck. A slow adapter can delay document pickup. A slow process can increase queue time. A slow database can cause execution state delays or retries. A network problem can make the flow look like an application issue even when the application itself is fine.

## Troubleshooting map

- Document never arrives: check adapter, protocol, network, and credentials.
- Document arrives but does not process: check process rules, partner configuration, and database state.
- Document processes but does not deliver: check outbound adapter, target endpoint, and security settings.
- System is slow under load: check DB response, CPU saturation, thread contention, and logging volume.

## How the pieces work together

1. A document enters through an adapter.
2. The runtime validates and identifies the partner or route.
3. Business process logic decides what happens next.
4. The platform may translate, split, route, archive, or deliver the document.
5. State is stored in the database and logs are written for traceability.

## What the database does

- Stores configuration and partner definitions.
- Tracks process execution state.
- Supports recovery, audit, and troubleshooting.
- Helps the platform remain consistent across restarts and failures.

## What beginners should focus on

- The DB is not only for document content; it is central to platform control.
- Adapters are the bridge between the platform and the outside world.
- Performance issues can come from any layer, not only the application code.

## Hands-on goals

- Draw a simple architecture diagram.
- Show where an incoming file first lands and where state is persisted.
- Explain what happens if the database is slow or unavailable.

## Quiz

1. What does the database store in B2BI?
2. What is the role of an adapter?
3. Why can performance issues appear in more than one layer?

## Quiz answers

1. It stores configuration, partner definitions, document state, audit information, and execution history.
2. It connects B2BI to an external protocol or system and handles transport-specific communication.
3. Because the flow depends on connectivity, processing, and persistence, and any one of those layers can slow or break the transaction.

## Common mistakes

- Assuming all processing happens in memory.
- Overlooking adapter-specific settings and limitations.
- Ignoring the effect of database tuning on throughput.

## Checkpoint

You should be able to describe the role of each major component in one sentence.