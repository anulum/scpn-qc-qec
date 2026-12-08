<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QEC — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- code descriptions;
- syndrome data;
- decoder settings.

They grant no authority to:

- change a boundary or code distance;
- omit losses;
- present an estimate as a hardware result.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Rounds reordered between syndrome and decoder | Round ordering is recorded independently and checked |
| A changed boundary or omitted loss | The code description is part of the record; a mismatch is refused |
| A decoder judged only against itself | Results are compared with an established reference decoder |

## Residuals named, not removed

- **Noise models.** Logical rates hold for the noise model used; that model is recorded.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
