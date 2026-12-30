# FAQs

Path: Cortex Cloud Runtime Security > code-to-cloud > Code-to-Cloud > FAQs
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/code-to-cloud/code-to-cloud/faqs
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/code-to-cloud/code-to-cloud/faqs
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-to-cloud/code-to-cloud/faqs
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Find answers to common Code-to-Cloud questions.

**What is the difference between Application Security Coverage and Code-to-Cloud Coverage?** Application Security Coverage measures whether the right scanners are activated on an asset (SCA, SAST, Secrets, IaC). Code-to-Cloud Coverage measures whether an asset can be traced across the SDLC chain. Both are required for a complete posture assessment: scanner coverage tells you whether you are looking; Code-to-Cloud Coverage tells you whether you know what you are looking at.

**Does the dashboard support filters that span more than one hop?** No. The dashboard currently supports single-hop filters. For example, a filter that scopes the Code-2-Cloud Artifact view to repositories reaching a specific pipeline instance is not supported in this release.

**Can I export the Coverage data?** Yes, through the Code-to-Cloud Coverage public API. See [Reference E: Code-to-Cloud Coverage public API](references/reference-e-code-to-cloud-coverage-public-api.md). Direct CSV export of the per-stage map is not available in this release.
