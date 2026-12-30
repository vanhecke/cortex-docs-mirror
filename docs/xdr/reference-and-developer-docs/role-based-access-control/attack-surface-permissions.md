# Attack Surface permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Attack Surface permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/attack-surface-permissions
Products: cortex-xdr
Summary: Configure permissions for Attack Surface Management.
Attack Surface Management (ASM) identifies exposed assets, misconfigurations, and vulnerabilities on your organization's external-facing attack surface. This permission covers the following:

* Attack Surface Rules: Detection rules that generate issues when specific external exposures are found (e.g., exposed RDP, insecure SSH).
* Vulnerability Testing: An active scanning module that performs non-intrusive and intrusive tests against discovered services to validate CVEs and exposures, generating CVSS/EPSS scores.

#### Attack Surface Rules [](#uuid-7dd7ccd9-cf28-a991-1bc5-67bca96566b1_bridgehead-id23553198912618)

Attack Surface Rules permission controls access to:

* Modules → Attack Surface → Policies → Attack Surface Rules.
* Posture Management → Rules & Policies → Policies → Attack Surface Rules

For more information, see [Attack surface rules](../../detect-investigate-and-respond-to-threats/attack-surface-management/attack-surface-management-detections/attack-surface-rules.md).

- None: No access to the Attack Surface Rules page. — 
- View: SOC Tier 1 and 2 Analysts: Needs visibility into exposures and vulnerabilities for initial triage; should not modify rules or policies.
- View: Threat Hunter: Needs read access for threat research and correlation; typically does not modify rules or policies.
- View/Edit: SOC Tier 3 Analyst: Senior analysts who can tune attack surface rules.
- View/Edit: Security Engineer: Configures and tunes attack surface rules.

#### Required and recommended permissions

To effectively configure attack surface rules and active tests, administrators and analysts require deep visibility into the underlying asset inventory and the resulting security issues. Consider adding the following permissions:

- Asset Management: View — Required for Attack Surface Rules and Vulnerability Management to access the asset inventory where tested services and rules reside.
- Cases & Issues: View: Strongly recommended for Attack Surface Rules and Vulnerability Testing to view cases/issues generated from attack surface rules and vulnerability test findings.
- Cases & Issues: View/Edit: Recommended for Attack Surface Rules and Vulnerability Testing if required to triage/respond to issues from attack surface rules/vulnerability test findings.
- Attack Surface Rules: View — Strongly recommended for Vulnerability Testing. Provides visibility into the attack surface rules that define what is being tested. Helps users understand the context of vulnerability test results.
- Vulnerability Management: View — Recommended for Vulnerability Management. Provides access to the broader vulnerability management dashboards where test findings are aggregated into vulnerability issues. Useful for understanding the full lifecycle of a finding.
