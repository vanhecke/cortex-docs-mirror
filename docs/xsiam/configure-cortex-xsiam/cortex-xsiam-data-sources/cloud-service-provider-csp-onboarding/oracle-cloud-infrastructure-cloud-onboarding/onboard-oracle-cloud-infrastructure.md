# Onboard Oracle Cloud Infrastructure

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Oracle Cloud Infrastructure cloud onboarding > Onboard Oracle Cloud Infrastructure
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/onboard-oracle-cloud-infrastructure
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/onboard-oracle-cloud-infrastructure
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/onboard-oracle-cloud-infrastructure
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/onboard-oracle-cloud-infrastructure
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/onboard-oracle-cloud-infrastructure
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Follow the OCI onboarding wizard, and Cortex creates a custom authentication template to be executed in OCI.

Use the cloud onboarding wizard to integrate an Oracle Cloud Infrastructure (OCI) environment with Cortex XSIAM. The onboarding wizard requires minimal configuration to set up the integration. OCI onboarding operates at the tenancy (organization) scope and uses Cortex XSIAM-managed scanning. Optionally, configure the advanced settings to enable additional security capabilities such as agentless disk scanning and registry scanning, or to refine the compartment scope.

Cortex XSIAM generates a Terraform authentication template based on the configuration settings. The authentication template creates an IAM policy, an IAM group, and supporting identity resources in your OCI tenancy that grant Cortex XSIAM the required permissions. Execute the authentication template in OCI to complete the onboarding process. Executing the authentication template notifies Cortex XSIAM of the execution details. Cortex XSIAM then creates a new cloud instance.
