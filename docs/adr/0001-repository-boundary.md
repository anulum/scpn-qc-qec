<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QEC — repository foundation
-->

# Decision: keep error-correction analysis and resource estimation in SCPN QC QEC

## Context

Error-correction analyses depend on details that are easy to change unnoticed: boundaries, losses, round order and code distance. A dedicated package with explicit code descriptions and a reference decoder keeps those details part of every result.

## Decision

**What SCPN QC QEC owns:**

- code description;
- syndrome record;
- logical observable;
- decoder comparison;
- resource estimate.

**What it imports:** only SCPN QC Core and SCPN QC Sim, for primitives and simulation.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| simulation of noisy circuits | SCPN QC Sim |
| independent decoder verification | Decoder Witness |
| error mitigation | SCPN QC Mitigation |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every logical result names its decoder and reference.
- Independent decoder verification stays in Decoder Witness.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
