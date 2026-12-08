<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QEC — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC QEC is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Describe.** A code is described with its distance, boundaries and loss model.
2. **Record.** Syndromes are recorded by round with independent ordering.
3. **Decode.** A decoder produces logical outcomes, compared with an established reference decoder.
4. **Estimate.** Fault-tolerant resources are estimated with every assumption stated.

## Ownership

**This project owns** the planned SCPN QC QEC records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| simulation of noisy circuits | SCPN QC Sim |
| independent decoder verification | Decoder Witness |
| error mitigation | SCPN QC Mitigation |

## Interpretation

- **Reference first.** A decoder result counts only beside an established reference decoder.
- **Assumptions are results.** A resource estimate without its assumptions is incomplete.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
