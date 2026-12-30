# The shell script for Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > The shell script for Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: For Azure outposts with your own app registration (BYOA): run this helper shell script to create the app registration and, optionally, the scanner managed identities, and retrieve their IDs for the ou

> **Note:** **Note:** This topic applies only to Azure outposts where you turn on **Bring Your Own App Registration**. If Cortex creates the app registration for you, skip this topic.

The script described and included on this page is an example of how to provision the Azure resources that you need to bring your own app registration (BYOA). You can run it as-is, or treat it as a reference and create the equivalent resources by hand or via your own IaC.

The script creates the Entra-side identities and delegates the minimum Azure RBAC the Terraform runner needs, so that the subsequent `terraform apply` can attach all Federated Identity Credentials (FICs) without ever holding a client secret or any Entra-level powers of its own.


## Parts

- [Part 2](the-shell-script-for-azure-app-registration--02-readme-style-details.md)
- [Part 3](the-shell-script-for-azure-app-registration--03-troubleshooting.md)
- [Part 4](the-shell-script-for-azure-app-registration--04-part-4.md)
