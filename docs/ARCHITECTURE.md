<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QEC — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Code description | A code with its distance, boundaries and loss model | Distance, boundaries and losses stated |
| Syndrome record | Detection events by round, with their ordering | Independent round ordering |
| Logical observable | A logical outcome with the decoder that produced it | Decoder identity and settings |
| Decoder comparison | A comparison with an established reference decoder | Reference decoder and matched inputs |
| Resource estimate | Fault-tolerant resources with every assumption | Assumptions and their sources |

## Isolation

- **No hardware claim.** Estimates are model outputs and say so.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_qec.code_description.v1`
- `scpn_qc_qec.syndrome_record.v1`
- `scpn_qc_qec.logical_observable.v1`
- `scpn_qc_qec.decoder_comparison.v1`
- `scpn_qc_qec.resource_estimate.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
