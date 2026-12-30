# Create the Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > Create the Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: For Azure outposts with your own app registration (BYOA): create the Entra ID app registration and its service principal, with the shell script or in the Azure portal, and record the IDs for the wizar

> **Note:** **Note:** This topic applies only to Azure outposts where you turn on **Bring Your Own App Registration**. If Cortex creates the app registration for you, skip this topic.

This topic describes how to create the Microsoft Entra ID app registration that the outpost uses to authenticate into your monitored Azure subscription. Create it after you complete the prerequisites, and before you create the outpost.

Create the app registration using one of the following methods:

* [With a shell script (recommended)](#with-a-shell-script-recommended): A helper script runs the required Azure CLI commands in a single command, adds the Terraform runner as an owner of the app registration, and optionally creates the scanner managed identities in a resource group you control. Use this method when you can run bash on your workstation and want the fastest, least error-prone path.
* [Manually in the Azure portal](#manually-in-the-azure-portal): You click through the Microsoft Entra ID blade to create the app registration, copy its identifiers, and add the Terraform runner as an owner. Use this method when you cannot run the shell script (for example, in a portal-only environment) or when your organization requires a visual audit trail of each step. The manual method does not create scanner-managed identities, so Cortex creates them for you during outpost deployment.


## Parts

- [Part 2](create-the-azure-app-registration--02-with-a-shell-script-recommended.md)
- [Part 3](create-the-azure-app-registration--03-manually-in-the-azure-portal.md)
