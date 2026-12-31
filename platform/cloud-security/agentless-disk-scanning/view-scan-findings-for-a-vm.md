# View scan findings for a VM
> View Agentless disk scanning findings for a VM or VM image in the asset inventory.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/agentless-disk-scanning/view-scan-findings-for-a-vm, cortex-cloud-posture-management/agentless-disk-scanning/view-scan-findings-for-a-vm, cortex-cloud-runtime-security/agentless-disk-scanning/view-scan-findings-for-a-vm

View findings to investigate the security issues that ADS found on a VM or VM image.

### Prerequisites for viewing findings

Before you view findings, make sure that you have the following:

* A VM or VM image that ADS scanned at least once.
* A Cortex role with Asset Inventory permissions set to View.

### How to view scan findings

To view findings, do the following:

1. Select **Inventory → All Assets**.
2. Search for [VM Instances](../../detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/vm-instances-assets.md) or [VM Images](../../detect-investigate-and-respond-to-threats/asset-management/asset-classes/compute-assets/vm-instances-assets.md).
3. Select the VM or VM image.
4. Select a findings tab, such as **Vulnerabilities**, **SBOM**, **Malware**, **Secrets**, or **Compliance**.
5. To investigate a finding, select the finding and open the related issue.

From an issue, you can investigate the finding, assign the issue or start remediation. For more information, see [Review findings](../../detect-investigate-and-respond-to-threats/investigation-and-response/review-findings.md).
