---
description: >-
  Score the trustworthiness of the container images you build and rank the
  fixes.
tags:
  - cortex-cloud
  - appsec
---

# Trustchain Center

Trustchain Center is the Supply Chain Security dashboard that scores how trustworthy the container images your organization builds and ships are, shows where in the delivery lifecycle the risk is concentrated, and ranks the fixes that raise the score most.

**Trustchain Center answers one question on one page**: how trustworthy is the software we ship, and which single fix improves that most? Without Trustchain Center, answering that question means reading artifact trust, pipeline risk, compliance standing, and supply chain attack exposure in separate tables.

**Scope**: Trustchain Center measures and prioritizes. It reads the results of Supply Chain Security scanning and links to the finding tables and asset panels where remediation happens. It does not scan, block, or alert on its own.

#### What you use Trustchain Center for

**Routine posture review**

* Image trust and estate coverage Score
* Risk source breakdown and team ownership Trust Factors
* SDLC bottleneck / risk concentration Risk Hotspots Across the Supply Chain

**Remediation prioritization**

* Highest-ROI fixes by Trust Score point gain Recommended High-Impact Actions

**Incident and threat response**

* Exposure to newly announced supply chain attacks Latest Supply Chain Attacks

**Compliance and benchmark tracking**

* Assessed coverage for OWASP CI/CD, CIS GitHub/GitLab Compliance Coverage

### Prerequisites

| Prerequisite                | Requirement                                                                                                                                                                                                             |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| License                     | An active Cortex Cloud license                                                                                                                                                                                          |
| Permissions                 | Same permissions needed to view the asset inventory (View)                                                                                                                                                              |
| Data                        | At least one data source onboarded and at least one Supply Chain Security scan completed                                                                                                                                |
| Data visibility             | Data scope does not apply. Every user who opens Trustchain Center sees the same tenant-wide figures, even when the user's data scope is restricted elsewhere                                                            |
| Destination access controls | <p>When you pivot from the dashboard, destination permissions require specific access controls for the target page (such as Issues, Findings, or Asset Inventory) to view its details or act on its data</p><p><br></p> |

#### Who uses Trustchain Center

* **AppSec manager**. Assess environment-wide trust posture, track compliance coverage, and identify which delivery phase warrants investment
* **AppSec practitioner**. Identify the highest-impact remediation actions, pivot into the finding tables that hold them, and confirm exposure to named attacks
