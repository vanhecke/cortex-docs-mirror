# View scan findings for a VM

Path: Cortex Cloud Posture Management > Agentless disk scanning > View scan findings for a VM
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/agentless-disk-scanning/view-scan-findings-for-a-vm
Products: cortex-cloud, cortex-cloud-posture
Summary: View Agentless disk scanning findings for a VM or VM image in the asset inventory.
View findings to investigate the security issues that ADS found on a VM or VM image.

### Prerequisites for viewing findings

Before you view findings, make sure that you have the following:

* A VM or VM image that ADS scanned at least once.
* A Cortex Cloud role with Asset Inventory permissions set to View.

### How to view scan findings

To view findings, do the following:

1. Select **Inventory → All Assets**.
2. Search for [VM Instances](../cloud-inventory-and-environment/asset-classes/compute-assets/vm-instances-assets.md) or [VM Images](../cloud-inventory-and-environment/asset-classes/compute-assets/vm-images-assets.md).
3. Select the VM or VM image.
4. Select a findings tab, such as **Vulnerabilities**, **SBOM**, **Malware**, **Secrets**, or **Compliance**.
5. To investigate a finding, select the finding and open the related issue.

From an issue, you can investigate the finding, assign the issue or start remediation. For more information, see [Review findings](../cases-and-issues/investigation-and-response/review-findings.md).
