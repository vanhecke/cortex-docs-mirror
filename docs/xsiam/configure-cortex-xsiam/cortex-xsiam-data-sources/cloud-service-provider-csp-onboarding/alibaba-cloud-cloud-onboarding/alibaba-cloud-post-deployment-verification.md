# Alibaba Cloud post-deployment verification

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud post-deployment verification
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: After you have completed the Alibaba Cloud onboarding wizard and you have deployed the authentication template in Alibaba Cloud, verify that the deployment succeeded.

After you have deployed the authentication template in Alibaba Cloud, verify that it was successfully deployed. In Cortex XSIAM, select **Data Sources & Integrations → Cloud Accounts**. Verify the following:

* The original cloud instance remains in "Pending" state. For more details on pending instances, see Understand pending instances.
* A new cloud instance appears in the cloud accounts list (separate from the pending instance).
* The new cloud instance shows status "Connected".
* The discovery scan starts automatically for every discovered account.
* Assets appear in the **Asset Inventory** as discovery progresses.

### **Troubleshooting Alibaba Cloud onboarding**

If no new cloud instance appears, ensure you [manually connect the cloud instance](../manually-connect-a-cloud-instance.md) to create the instance from the pending cloud instance.
