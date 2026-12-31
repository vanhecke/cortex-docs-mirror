# Agentless file integrity monitoring
> Agentless file integrity monitoring (FIM) detects when monitored files and directories on your cloud VMs are created, modified or deleted, without installing an agent.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/agentless-file-integrity-monitoring, cortex-cloud-posture-management/agentless-file-integrity-monitoring/agentless-file-integrity-monitoring, cortex-cloud-runtime-security/agentless-file-integrity-monitoring/agentless-file-integrity-monitoring

[only XSIAM]

**Note:**
**License**: This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Posture Security or the Cloud Runtime Security add-on and the FIM add-on.

[/only]

[only CLOUD-PM CLOUD-RT]

**Note:**
**License**: Requires Cortex and the FIM add-on.

[/only]

Agentless file integrity monitoring (FIM) is a capability of Agentless disk scanning (ADS) that detects when monitored files and directories on cloud virtual machines (VMs) are created, modified, or deleted.

Agentless FIM extends file monitoring to cloud VMs where you can’t or don’t want to install an agent. ADS scans cloud VMs periodically and compares each scan with the previous one. When a policy is created or modified, the first scan of a VM establishes a baseline. Starting with the second scan, agentless FIM reports any changes detected since the previous scan.

Agentless FIM provides the following benefits:

* **Increased FIM coverage**: Agentless FIM monitors file changes on cloud VMs where you can’t or don't want to install an agent.
* **No impact on workloads**: Agentless FIM monitoring doesn't affect the performance or stability of your applications.
* **Focused monitoring**: You choose the files and directories to monitor and the types of changes to track.
* **Agentless FIM events visibility and investigation**: Agentless FIM events are visible in the **Agentless** tab on the **File Integrity Monitoring → Events** page. They are also displayed in the asset inventory card as an insight named **FIM Events Detected**, along with aggregated findings. You can also use XQL query to search agentless FIM events.

To set up agentless FIM, complete the following tasks:

1. Create a FIM rule group or re-use the predefined rule groups that define the files and directories to monitor.
2. [Create an agentless FIM policy](agentless-file-integrity-monitoring/create-an-agentless-fim-policy.md) to apply the rule groups to your VMs.
3. [View agentless FIM events](agentless-file-integrity-monitoring/view-agentless-fim-events.md) to review the file changes.
