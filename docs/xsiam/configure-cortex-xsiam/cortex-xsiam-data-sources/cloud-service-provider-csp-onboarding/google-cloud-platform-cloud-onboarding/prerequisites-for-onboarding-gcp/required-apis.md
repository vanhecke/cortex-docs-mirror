# Required APIs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Prerequisites for onboarding GCP > Required APIs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/prerequisites-for-onboarding-gcp/required-apis
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security

### Why Enabling APIs is Required

In Google Cloud Platform (GCP), services operate under a modular, opt-in architecture. By default, a newly created GCP project keeps the vast majority of Google Cloud APIs disabled. Enabling specific APIs during onboarding grants your project explicit permission to interact with the underlying Google Cloud services. If a required API is disabled, Cortex XSIAM cannot access that service, preventing us from discovering or scanning those assets.

The list below covers all APIs Cortex XSIAM needs to run full asset discovery across every supported GCP service. This is not tied to which security capabilities you have configured. If you have not enabled DSPM, for instance, Cortex XSIAM still discovers your database assets, but it does not scan them. The APIs control what we can see, not what we act on.

Your deployment may only use a subset of these services. Enabling the full list ensures complete coverage and allows Cortex XSIAM to maintain a real-time, up-to-date asset inventory across all your services, even as your usage expands.


## Parts

- [Part 2](required-apis--02-where-to-enable-each-api.md)
- [Part 3](required-apis--03-part-3.md)
- [Part 4](required-apis--04-apis-required-by-specific-security-capabilities.md)
