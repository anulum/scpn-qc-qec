<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QEC — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_qec_header.png" width="1280" alt="SCPN QC QEC — detection events across surface-code rounds lead to a candidate correction path">
</p>

# SCPN QC QEC

[![Repository correctness](https://github.com/anulum/scpn-qc-qec/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-qec/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981627.svg)](https://doi.org/10.5281/zenodo.24981627)

SCPN QC QEC is being built as the error-correction analysis of the SCPN quantum computing repositories: codes, syndromes, logical observables, decoder interfaces and fault-tolerant resource estimates. It covers:

- code descriptions with their distance, boundaries and loss model;
- syndrome records with independent round ordering;
- logical observables and their comparison with an established reference decoder;
- fault-tolerant resource estimates with every assumption stated.

SCPN QC QEC is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no decode or estimate command, no registered record format, and no decoded syndrome or resource estimate.

**What does not exist yet:**

- a decoder interface or its CI;
- a syndrome or logical-observable record;
- a resource estimate;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Code description | A code with its distance, boundaries and loss model |
| Syndrome record | Detection events by round, with their ordering |
| Logical observable | A logical outcome with the decoder that produced it |
| Decoder comparison | A comparison with an established reference decoder |
| Resource estimate | Fault-tolerant resources with every assumption |

**Static imports:** only SCPN QC Core and SCPN QC Sim, for primitives and simulation. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing error-correction analyses and resource reports at a pinned release, by digest, for parity checks |

**Downstream:** error-correction and resource-estimation users read its records; Decoder Witness checks decoder results independently.

**Explicit non-claims and operating boundaries:**

- A changed boundary, an omitted loss or an incompatible code distance is refused.
- Every logical result names the decoder that produced it and is compared with an established reference decoder.
- A resource estimate is a model output with its assumptions, not a hardware result.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every logical observable will be compared with an established reference decoder on the same syndromes with independent round ordering, and every resource estimate will list its assumptions and sources.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981627](https://doi.org/10.5281/zenodo.24981627), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a decoded syndrome, a logical observable or a resource estimate.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
