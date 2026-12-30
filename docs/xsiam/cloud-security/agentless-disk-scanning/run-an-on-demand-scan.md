# Run an on-demand scan

Path: Cortex XSIAM Documentation > Cloud Security > Agentless disk scanning > Run an on-demand scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/agentless-disk-scanning/run-an-on-demand-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/agentless-disk-scanning/run-an-on-demand-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/agentless-disk-scanning/run-an-on-demand-scan
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Run an on-demand Agentless disk scan of a single VM to get current findings without waiting for the next scheduled scan.

Run an on-demand scan to get current findings for a VM, for example after you patch a vulnerability or create a new VM.

### Prerequisites

Before you run an on-demand scan, make sure that you have the following:

* A VM in a cloud account with ADS turned on.
* A VM that ADS supports and that is inside the scan scope.

### How to run an on-demand scan

To run an on-demand ADS scan, do the following:

1. Select **Inventory → All Assets**.
2. Search for **VM Instances**.
3. Select the VM.
4. In the header of the asset card, open the action menu (**⋮**).
5. Click **Rescan**.

ADS scans the VM. After the scan finishes, the asset details show the new scan time and the updated findings.
