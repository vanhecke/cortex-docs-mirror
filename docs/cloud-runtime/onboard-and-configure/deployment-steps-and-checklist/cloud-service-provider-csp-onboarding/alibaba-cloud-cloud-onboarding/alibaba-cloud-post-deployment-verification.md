# Alibaba Cloud post-deployment verification

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud post-deployment verification
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification
Products: cortex-cloud-runtime, cortex-cloud
Summary: After you have completed the Alibaba Cloud onboarding wizard and you have deployed the authentication template in Alibaba Cloud, verify that the deployment succeeded.
After you have deployed the authentication template in Alibaba Cloud, verify that it was successfully deployed. In Cortex Cloud, select **Data Sources & Integrations → Cloud Accounts**. Verify the following:

* The original cloud instance remains in "Pending" state. For more details, see [Pending cloud instances](../pending-cloud-instances.md).
* A new cloud instance appears in the cloud accounts list (separate from the pending instance).
* The new cloud instance shows status "Connected".
* The discovery scan starts automatically for every discovered account.
* Assets appear in the **Asset Inventory** as discovery progresses.
* If you enabled agentless disk scanning, the **Agentless Disk Scanning** capability shows the **Connected** status.

### **Troubleshooting Alibaba Cloud onboarding**

If no new cloud instance appears, [manually connect the cloud instance](../manually-connect-a-cloud-instance.md) to create the instance from the pending cloud instance.
