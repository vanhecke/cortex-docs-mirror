# Onboard IBM Cloud

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > Onboard IBM Cloud
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/onboard-ibm-cloud
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/onboard-ibm-cloud
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/onboard-ibm-cloud
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/onboard-ibm-cloud
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Follow the IBM Cloud onboarding wizard, deploy the Terraform authentication template, and manually connect the cloud instance to onboard IBM Cloud.

Use the cloud onboarding wizard to integrate an IBM Cloud account with Cortex XSIAM. The onboarding wizard requires minimal configuration. You can optionally define the scope of IBM Cloud regions and add tags to the service ID that Cortex XSIAM creates.

Cortex XSIAM generates a Terraform authentication template based on the configuration settings. You run the template in your IBM Cloud account, and then manually connect the cloud instance with the template outputs. Unlike other cloud service providers, manually connecting the cloud instance is a required step for IBM Cloud.

Complete the following tasks in order:

1. [Prerequisites for onboarding IBM Cloud](prerequisites-for-onboarding-ibm-cloud.md)
2. [How to onboard IBM Cloud](how-to-onboard-ibm-cloud.md)
3. [Deploy the Terraform authentication template in IBM Cloud](deploy-the-terraform-authentication-template-in-ibm-cloud.md)
4. [IBM Cloud post-deployment verification](ibm-cloud-post-deployment-verification.md)
