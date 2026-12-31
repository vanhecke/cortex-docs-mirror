# Onboard Alibaba Cloud
> Follow the Alibaba Cloud onboarding wizard and Cortex creates a custom CloudFormation authentication template to be deployed in Alibaba Cloud.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/onboard-alibaba-cloud, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/onboard-alibaba-cloud, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/onboard-alibaba-cloud, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/onboard-alibaba-cloud

Use the cloud onboarding wizard to integrate an Alibaba Cloud environment with Cortex. The onboarding wizard requires minimal configuration to set up the integration. You can optionally define the scope of the Alibaba regions and have tags automatically added to any new resources created by Cortex.

Cortex generates a Terraform authentication template based on the configuration settings. The authentication template grants required permissions to Cortex. Execute the authentication template in Alibaba Cloud. When the deployment completes, Cortex connects the cloud instance automatically.
