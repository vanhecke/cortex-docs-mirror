---
description: Default and optional columns in the package table.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Package table columns

This appendix lists the columns of the main package table. Default columns are displayed in the listed order; hidden columns can be enabled by the user.

**Default columns (in order):**

| Column                       | Description                                                                                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                         | Package name                                                                                                                                                           |
| Version                      | Package version                                                                                                                                                        |
| Package Type                 | `oss` or `os`. CAS contributes OSS only; CWP contributes both                                                                                                          |
| Package Manager              | Package manager for the package                                                                                                                                        |
| Insights                     | Posture signals: Malicious, Deprecated, or both                                                                                                                        |
| Used In                      | Aggregated usage across Code, Deploy, and Runtime                                                                                                                      |
| Vulnerabilities severity bar | CVE issue counts by severity; counts link to the CAS Vulnerabilities Issues page (CAS and CWP vulnerabilities), filtered by the row's Package Name and Package Version |

**Hidden columns (available, not shown by default):**

| Column                     | Description                                                                            |
| -------------------------- | -------------------------------------------------------------------------------------- |
| License                    | Package license                                                                        |
| Operational Risk           | Risk derived from popularity and maintenance. Populated for OSS packages from CAS only |
| Is AI/ML                   | Whether the package is an AI/ML package                                                |
| Business Application Names | Business applications associated with the package                                      |
| Dependency Type            | Direct or transitive dependency. Populated for OSS packages from CAS only              |
| Popularity                 | Popularity metric component of operational risk                                        |
| Maintenance                | Maintenance metric component of operational risk                                       |
