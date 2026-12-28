---
description: Read trust, risk location, and recommended fixes on the dashboard.
tags:
  - cortex-cloud
  - appsec
---

# Understand Trustchain Center dashboard

The dashboard reads top to bottom: the top row measures trust and exposure, the middle locates where risk sits in the delivery lifecycle, and the bottom ranks the fixes.

### Filters

Three controls at the top of the page set the dashboard scope:

* **All applications** (n): Scopes the page to one or more business applications. Leave unset for the whole tenant
* **7D / 30D / 90D / All time**: Limits the page to artifacts first observed in the window. Opens on All time
* **Add filters**: Adds one or more fields (Trust level, Artifact type, Container type, Signed, Runtime, Artifact discovery state). Choose a field from Select field, then choose a value

**Exceptions** (Always tenant-wide): The following widgets ignore your filters and always show data for your entire tenant: Compliance Coverage, Latest Supply Chain Attacks, and the risk map with Include unmapped Findings on always report the whole tenant.

For filter values, see [reference-a-dashboard-filters](trustchain-center-references/reference-a-dashboard-filters "mention").

### Dashboard widgets

| Widget                                | What it shows                                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Score                                 | The average Trust Score of the scored artifacts in scope, as a trust level and percentage, with the coverage line (n / total Artifacts calculated) and a count per trust level |
| Trust Factors                         | Open findings in three categories: SBOM Risks, Dev Environment, Attestation Risks                                                                                              |
| Latest Supply Chain Attacks           | Named supply chain attacks, each with a count or Not detected                                                                                                                  |
| Compliance Coverage                   | The share of controls assessed for OWASP Top 10 CI/CD Security Risks, CIS GitHub Benchmark, and CIS GitLab Benchmark                                                           |
| Risk Hotspots Across the Supply Chain | Open findings per delivery phase, tagged by how much of the total risk each phase carries                                                                                      |
| Recommended High-Impact Actions       | The top three fixes per category, ranked by trust uplift                                                                                                                       |

### Reading the Score

The Trust Score belongs to a single artifact, which is a container image. The score reflects the findings in the image's packages, build pipelines, and signatures. The Score widget averages the scored artifacts only. Artifacts shown as N/A have no code-to-cloud trace and are left out, so read the coverage line first.

For trust level boundaries, see [reference-b-trust-levels](trustchain-center-references/reference-b-trust-levels "mention").

### Reading Trust Factors

* **SBOM Risks**: vulnerabilities (CVEs), malicious packages, license compliance issues, and package operational health
* **Dev Environment**: CI/CD pipeline misconfigurations, version control flaws, and build environment risks
* **Attestation Risks**: pipelines that push images without signing them, pipelines that sign images without a scan step, and signing or verification failures reported by the [Cortex CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cli)

**Note**: Trust Factors counts distinct findings, not affected images. A vulnerability present in 200 images adds one to SBOM Risks. The count measures remediation work, not inventory size.

### Reading Compliance Coverage

Compliance Coverage reports how many controls in each standard have been assessed (assessed controls divided by total controls). It is not a pass rate.

### Reading Risk Hotspots Across the Supply Chain

The Risk Hotspots Across the Supply Chain section (the SDLC Risk Map) shows six phase cards: Development, Source, Build, Deploy, Runtime, and Dependencies. Each phase carries a density tag:

| Tag      | Share of total risk | Recommended response         |
| -------- | ------------------- | ---------------------------- |
| Dense    | More than 40%       | Investigate this phase first |
| Moderate | 20% to 40%          | Plan remediation             |
| Low      | Less than 20%       | No phase-level action        |

Five risk hotspot phases count High risks. Selecting a phase opens the Supply Chain Security All Findings table, filtered by the findings in the phase. Runtime counts deployed Artifacts instead and does not open a finding table.

Include unmapped Findings is OFF by default, so the map shows only findings traced to an artifact and follows the filters scope. Turn it ON to see every open finding in the tenant, ignoring the filters.

For when to use each view, see [reference-c-coverage-and-unmapped-findings](trustchain-center-references/reference-c-coverage-and-unmapped-findings "mention").

### Reading Recommended High-Impact Actions

Recommended High-Impact Actions lists the top three fixes in each tab (SBOM, Environment, Attestation), ranked by trust uplift (the projected Trust Score gain) rather than severity. Select View details to see the evidence, affected artifacts, and remediation guidance.

To work the list, see [Step 4: Fix](../investigate-artifacts-prioritize-and-remediate#step-4-fix).

<br>
