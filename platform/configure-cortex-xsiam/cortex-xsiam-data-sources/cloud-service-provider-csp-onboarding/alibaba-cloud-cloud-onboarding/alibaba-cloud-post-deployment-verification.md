# Alibaba Cloud post-deployment verification
> After you have completed the Alibaba Cloud onboarding wizard and you have deployed the authentication template in Alibaba Cloud, verify that the deployment succeeded.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-post-deployment-verification

After you have deployed the authentication template in Alibaba Cloud, verify that it was successfully deployed. In Cortex, select **Data Sources & Integrations → Cloud Accounts**. Verify the following:

[only XSIAM XDR CLOUD-PM]

* The original cloud instance remains in "Pending" state. For more details on pending instances, see Understand pending instances.
* A new cloud instance appears in the cloud accounts list (separate from the pending instance).
* The new cloud instance shows status "Connected".
* The discovery scan starts automatically for every discovered account.
* Assets appear in the **Asset Inventory** as discovery progresses.

[/only]

[only CLOUD-RT]

* The original cloud instance remains in "Pending" state. For more details, see [Pending cloud instances](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/pending-cloud-instances.md).
* A new cloud instance appears in the cloud accounts list (separate from the pending instance).
* The new cloud instance shows status "Connected".
* The discovery scan starts automatically for every discovered account.
* Assets appear in the **Asset Inventory** as discovery progresses.
* If you enabled agentless disk scanning, the **Agentless Disk Scanning** capability shows the **Connected** status.

[/only]

### **Troubleshooting Alibaba Cloud onboarding**

[only XSIAM XDR CLOUD-PM]

If no new cloud instance appears, ensure you [manually connect the cloud instance](../manually-connect-a-cloud-instance.md) to create the instance from the pending cloud instance.

[/only]

[only CLOUD-RT]

If no new cloud instance appears, [manually connect the cloud instance](../manually-connect-a-cloud-instance.md) to create the instance from the pending cloud instance.

[/only]
