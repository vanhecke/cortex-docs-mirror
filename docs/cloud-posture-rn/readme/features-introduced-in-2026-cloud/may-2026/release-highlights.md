# Release Highlights

Path: Cortex Cloud Posture Management Release Information > Features introduced in 2026 > May 2026 > Release Highlights
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/features-introduced-in-2026-cloud/may-2026/release-highlights
Products: cortex-cloud, cortex-cloud-posture
The following are the key highlights for this release.

**Expanded AI Visibility and Governance**
- DESCRIPTION: Expanded AI Visibility and Governance enables teams to easily identify AI applications running in cloud workloads and detect vulnerabilities that may expose AI pipelines or environments. Newly added support for GCP Vertex Model Garden helps teams control model proliferation, track usage patterns, and maintain a complete AI Bill of Materials (AI-BOM).

**Unified human identities**
- DESCRIPTION: Unified Human Identities help teams understand true access relationships, prioritize identity risk, and detect excessive or risky privileges at the human level by creating a single virtual identity that links a person's accounts across directories, cloud IdPs, and SaaS applications.

**Expanded DSPM support for on-premise databases**
- DESCRIPTION: Expanded DSPM support for on-premise databases enhances visibility into sensitive data stored in enterprise databases, outside of the cloud. Organizations with hybrid infrastructure can now identify data exposure risks and extend DSPM governance across both on-prem and cloud environments.

**New CSPM playbooks and quick actions**
- DESCRIPTION: New CSPM playbooks and quick actions expand automation coverage to help teams remediate internet exposed compute instances and cloud misconfigurations—across AWS, Azure, and GCP—using simple automated workflows and easy one-click actions.

**Native Snyk integration**
- DESCRIPTION: Snyk integration seamlessly ingests their SAST and SCA findings into Cortex Cloud to centralize visibility and improve prioritization and prevention without disrupting existing development processes

**Pre-runtime unified policy**
- DESCRIPTION: Simplify policy management with our new Unified AppSec policy engine. By consolidating build and registry image security into our existing code, drift, and supply chain framework, you can now manage detection and enforcement in one centralized place. This ensures a consistent security posture across every pre-deployment stage of the SDLC, protecting your artifacts from the first line of code to the final container image.
**Corresponding API update**s (/public_api/appsec/v1/policies):
- **Unified finding types**: Select multiple finding types at the same time to create a single policy for code, build and deploy- **New scan triggers**: Trigger scans for CI build Image and registry images- **Pipeline blocking**: Automatically prevent CI builds when image findings violate policies- **SBAC**: Apply scoped access controls during  policy creation
 |
