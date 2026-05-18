# EDI Fundamentals: X12 and EDIFACT

## Overview

EDI, or Electronic Data Interchange, is a structured way to exchange business documents such as purchase orders, invoices, and shipping notices. Two major standards are X12 and EDIFACT.

## Diagram

```mermaid
flowchart TB
	A[Envelope] --> B[Header Segments]
	B --> C[Transaction Set / Message Body]
	C --> D[Trailer Segments]
	B --- E[X12: ISA/GS/ST]
	B --- F[EDIFACT: UNB/UNH]
```

## X12 basics

- Common in North American business exchanges.
- Uses segments arranged in a fixed structure.
- Has envelope layers such as ISA, GS, ST, and corresponding trailers.

## Detailed X12 walkthrough

An X12 document usually begins with an interchange envelope, then a functional group, then one or more transaction sets. The envelope carries routing and control data, while the transaction set carries the business content. The control numbers in the envelopes help receivers match acknowledgments and detect duplicates. In real projects, a trading partner implementation guide defines exactly which segments are mandatory, which are optional, and what values are allowed.

## EDIFACT basics

- Common in international business exchanges.
- Uses segments and envelopes such as UNB, UNH, and their trailers.
- Supports standardized global business messaging.

## Detailed EDIFACT walkthrough

EDIFACT also uses envelope structures, but the segment names and conventions differ from X12. The interchange and message headers carry sender, recipient, control, and message type information. Like X12, EDIFACT relies on implementation guides because the standard alone does not describe every business rule needed by a partner.

## How to read an EDI file

1. Identify the standard first.
2. Find the envelope header and trailer.
3. Check the control numbers.
4. Locate the business document type.
5. Verify whether the partner expects an acknowledgment.
6. Compare the data fields against the implementation guide.

## Real-world handling in B2BI

B2BI typically receives the raw EDI file, validates the envelope, checks the partner profile, and then routes the payload to the correct process. The platform may split multiple transaction sets, translate the data into another structure, or preserve the original file for audit. When something goes wrong, the problem is often one of four things: bad syntax, wrong envelope data, unsupported business content, or mismatched control numbers.

## Troubleshooting tips

- If the file is rejected immediately, look at envelope structure and syntax.
- If the file is accepted but not routed, look at partner mapping and document type rules.
- If the acknowledgment is missing, look at control numbers, delivery settings, and partner expectations.
- If translation fails, compare the source values to the implementation guide and mapping rules.

## Important concepts

- Segment: a logical line in the document.
- Element: a field inside a segment.
- Envelope: metadata around the message.
- Control number: helps track and match documents and acknowledgments.
- Acknowledgment: confirms receipt or reports an error.

## What beginners should learn first

- How to read the top and bottom envelopes.
- How to identify the message type.
- How control numbers help with tracking.
- Why partner-specific implementation guides matter.

## Hands-on goals

- Identify envelope segments in a sample X12 message.
- Identify envelope segments in a sample EDIFACT message.
- Compare how the same business document might look in each standard.

## Quiz

1. What is the purpose of an EDI envelope?
2. What is one difference between X12 and EDIFACT?
3. Why are control numbers important?

## Quiz answers

1. The envelope identifies sender, receiver, document grouping, and control information needed to process the file.
2. They use different segment names and conventions, with X12 common in North America and EDIFACT common internationally.
3. They help match messages, detect duplicates, and correlate acknowledgments.

## Common mistakes

- Confusing standard syntax with business meaning.
- Ignoring implementation guides and assuming the standard alone is enough.
- Overlooking acknowledgments and control-number matching.

## Checkpoint

You should be able to tell whether a file is X12 or EDIFACT and explain its envelope structure.