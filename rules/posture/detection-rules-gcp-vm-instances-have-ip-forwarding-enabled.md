# GCP VM instances have IP Forwarding enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000144
FType: GCP VM instances have IP Forwarding enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instances-have-ip-forwarding-enabled

## Description

GCP Virtual Machine instances with IP forwarding enabled pose a significant security risk, allowing unintended network traffic and potential exploitation. IP forwarding, a Virtual Machine setting, enables instances to route network traffic beyond their intended destination. Disabling this feature ensures that a Virtual Machine only processes traffic directly destined for it. Failure to disable IP forwarding creates a misconfiguration, exposing the instance to attacks like IP spoofing and man-in-the-middle attacks by allowing the Virtual Machine to forward traffic from untrusted sources. The impact of this misconfiguration could be severe, resulting in data breaches, unauthorized access, and lateral movement within the cloud environment. Enforcing this best practice helps prevent unintended network exposure and enhances the overall security posture by limiting the attack surface. To mitigate this risk, ensure IP forwarding is disabled on all GCP Virtual Machine instances unless explicitly required for a specific, well-defined purpose. Regularly review and audit Virtual Machine configurations to identify and remediate any instances with IP forwarding enabled. Implement strong network segmentation and access control lists to further restrict network traffic.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: GCP VM instances IP forwarding feature cannot be updated. After an instance is created, the IP forwarding field becomes read-only. So to fix this alert, Create a new VM instance with IP forwarding disabled, migrate all required data from reported VM to newly created and delete the VM instance reported. To create a new VM Instance with IP forwarding disabled: Login to GCP Portal Go to Computer Engine (Left Panel) Go to VM instances Click the CREATE INSTANCE button Specify other instance parameters as you desire Click Management, disk, networking, SSH keys Click Networking Click on the specific Network interfaces Set IP forwarding to Off Click on Done Click on Create button To Delete VM instance which has IP forwarding enabled: Login to GCP Portal Go to Computer Engine (Left Panel) Go to VM instances From the list of VMs, choose the reported VM Click on Delete button
