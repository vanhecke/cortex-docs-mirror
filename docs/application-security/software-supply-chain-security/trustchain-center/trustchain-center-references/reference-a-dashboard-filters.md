# Reference A: Dashboard filters

Path: Cortex Cloud Application Security > Software supply chain security > Trustchain Center > TrustChain Center references > Reference A: Dashboard filters
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/trustchain-center/trustchain-center-references/reference-a-dashboard-filters
Products: cortex-cloud, appsec
Summary: Filters on the Trustchain Center dashboard and the widgets they affect.
Filters are combined with **AND** logic and apply to Score, Trust Factors, the SDLC Risk Map, and Recommended High-Impact Actions. Latest Supply Chain Attacks and Compliance Coverage report tenant-wide and do not respond to any filter.

| Filter | Type | Values |
| --- | --- | --- |
| Business application | Multi-select, searchable, up to 10 selections | Business applications defined on the tenant. With none or all selected, the control renders as All applications (n), where n is the number of applications on the tenant; with a partial selection, the control renders as n applications, where n is the number selected. On a tenant with more than 10 applications, every application cannot be selected at once. \[UNCONFIRMED] Whether all selected yields the same population as none selected, including artifacts attributed to no business application, is pending confirmation; for an estate-wide reading, leave the filter unset and record it as unset. |
| Time range | Segmented control | 7D, 30D, 90D, All time. Opens on All time. Restricts the artifact-scoped widgets to artifacts first observed within the window; Compliance Coverage, Latest Supply Chain Attacks, and the SDLC Risk Map with Include unmapped Findings on are not affected. Pivots into finding tables re-apply the window to the date each finding was first observed. No custom or absolute date range is available. |
| Trust level | Multi-select | Very high, High, Medium, Low, N/A |
| Artifact type | Multi-select | Container |
| Container type | Multi-select | Runtime, Registry, Build |
| Artifact discovery state | Multi-select | Net-New, Pre-Existing. Classifies by scoring state, not by date — see below. |
| Signed | Yes / No / unset | Whether the artifact carries a signature |
| Runtime | Yes / No / unset | Whether the artifact is deployed |

**Signed** and **Runtime** offer **Yes**, **No**, or **Select all**. Selecting **Yes** or **No** restricts the page to artifacts with that value. Selecting **Select all** applies no restriction, the same as not adding the filter. Artifacts with no recorded value, such as an artifact with no pipeline for **Signed**, appear only under **Select all**.

Artifact discovery state is not a time-based filter. Despite the value names, Artifact discovery state classifies each artifact by whether Cortex Cloud could score it, not by when the artifact was discovered:

| Value | Artifacts included | Use when |
| --- | --- | --- |
| Net-New | Artifacts that carry a Trust Score | You want the scored population only, without setting individual trust levels. |
| Pre-Existing | Artifacts that carry no Trust Score but have a recorded pipeline relation | You want the artifacts that are traced to a pipeline yet still unscored — a scoring gap rather than a traceability gap. |

An artifact that carries no Trust Score and no pipeline relation falls in neither value, so filtering on Artifact discovery state excludes the untraced population entirely. To separate recently introduced artifacts from the existing estate, use Time range instead.
