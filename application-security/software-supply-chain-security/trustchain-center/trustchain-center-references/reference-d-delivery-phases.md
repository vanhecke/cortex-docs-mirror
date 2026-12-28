---
description: The six delivery phases in the SDLC Risk Map.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: Delivery phases

The SDLC Risk Map presents six phases in fixed order. Each of the five finding-bearing phases pivots to the Supply Chain Security finding table for that phase; the count line on those phases counts Critical and High findings only.

| Phase        | What the phase covers                                                                                    | Card reports   | Pivots to                  |
| ------------ | -------------------------------------------------------------------------------------------------------- | -------------- | -------------------------- |
| Development  | Risk in the developer environment                                                                        | {n} High risks | Development finding table  |
| Source       | Risk in version control systems and repositories                                                         | {n} High risks | Source finding table       |
| Build        | Risk in build pipelines and CI systems                                                                   | {n} High risks | Build finding table        |
| Deploy       | Risk in deployment paths and registries                                                                  | {n} High risks | Deploy finding table       |
| Runtime      | Deployed artifacts                                                                                       | {n} Artifacts  | No pivot                   |
| Dependencies | Risk in software packages, including vulnerabilities, licenses, malicious packages, and operational risk | {n} High risks | Dependencies finding table |

**Runtime is the exception in the map**. Where the other five phases report a High risks count and pivot to a finding table, Runtime reports an artifact count and does not pivot — selecting the Runtime card has no effect. The severity-selection step described in the inspect-and-pivot procedure applies to the five finding-bearing phases; Runtime has no finding severities to select.

Because Runtime counts a different kind of item, do not compare the Runtime count directly against the count on another phase card.

<br>
