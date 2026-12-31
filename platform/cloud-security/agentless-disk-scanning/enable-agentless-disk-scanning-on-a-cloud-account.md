# Enable Agentless disk scanning on a cloud account
> Enable Agentless disk scanning when you onboard a cloud account to Cortex, or add it to a cloud account that you have already onboarded.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/agentless-disk-scanning/enable-agentless-disk-scanning-on-a-cloud-account, cortex-cloud-posture-management/agentless-disk-scanning/enable-agentless-disk-scanning-on-a-cloud-account, cortex-cloud-runtime-security/agentless-disk-scanning/enable-agentless-disk-scanning-on-a-cloud-account

Enable ADS to start scanning the disks of the VMs and VM images in a cloud account. You can enable ADS when you onboard a new cloud account, or add ADS to a cloud account that you have already onboarded.

### Prerequisites for enabling ADS

Before you enable ADS, make sure that you have the following:

[only XSIAM CLOUD-PM]

* A Cortex role with **Data Sources** permissions set to **View/Edit**.
* The ADS permissions for your cloud provider. For details, see the following topics:
  * [AWS ADS permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads.md)
  * [Microsoft Azure ADS permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads.md)
  * [GCP ADS permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning.md)
  * [OCI ADS permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/ads.md)
  * [Alibaba Cloud provider permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions.md)
* For **Outpost Scan** on AWS, Azure or GCP, an [outpost](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding.md) that is connected to your tenant.

[/only]

[only CLOUD-RT]

* A Cortex Cloud role with **Data Sources** permissions set to **View/Edit**.
* The ADS permissions for your cloud provider. For details, see the following topics:
  * [AWS ADS permissions](../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads.md)
  * [Microsoft Azure ADS permissions](../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads.md)
  * [GCP ADS permissions](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning.md)
  * [OCI ADS permissions](../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/oracle-cloud-infrastructure-oci-provider-permissions/agentless-disk-scanning-ads.md)
  * [Alibaba Cloud ADS permissions](../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/agentless-disk-scanning.md)
* For **Outpost Scan** on AWS, Azure or GCP, an [outpost](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding.md) that is connected to your tenant.

[/only]

### How to enable ADS on a new cloud account

To enable ADS, select **Agentless disk scanning** when you onboard the cloud account. For the onboarding steps, see the topic for your cloud provider:

* [Onboard Amazon Web Services](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/how-to-onboard-amazon-web-services.md)
* [Onboard Microsoft Azure](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure.md)
* [Onboard Google Cloud Platform](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform.md)
* [Onboard Oracle Cloud Infrastructure](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/oracle-cloud-infrastructure-cloud-onboarding/how-to-onboard-oracle-cloud-infrastructure.md)
* [Onboard Alibaba Cloud](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/how-to-onboard-alibaba-cloud.md)

**Warning:**
**Warning**: If you turn off Agentless disk scanning, Cortex can't scan your compute instances or discover self-managed databases and AI models. This reduces your security visibility.

After the cloud instance and the **Agentless Disk Scanning** capability show the **Connected** status, ADS starts scanning in the next scan cycle. VMs that are waiting for their first scan show the **Pending** status.

#### Next steps after enabling ADS

* Review the findings. See [View ADS findings for a VM](view-scan-findings-for-a-vm.md).
* If ADS shows an error, see [Troubleshoot errors on cloud instances](../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/troubleshoot-errors-on-cloud-instances.md).
