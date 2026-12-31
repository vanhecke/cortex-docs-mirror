# GCP VM instance with Shielded VM Secure Boot disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001441
FType: GCP VM instance with Shielded VM Secure Boot disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-with-shielded-vm-secure-boot-disabled

## Description

GCP Compute Engine instances with Shielded VM Secure Boot disabled pose a significant security risk. Disabling this feature allows untrusted software to load during the boot process, potentially leading to system compromise. Shielded VM Secure Boot is a critical security feature within Google Cloud Platform's Compute Engine. It verifies the integrity of the boot process, ensuring only authorized software executes. Disabling it bypasses this crucial security check, making the Virtual Machine susceptible to rootkits and other malicious code that could execute before any security software is loaded. Attackers could gain unauthorized access and control of the instance. The impact of this misconfiguration could be severe, ranging from data breaches and unauthorized access to complete system compromise. Maintaining the integrity of the boot process is fundamental for system security. Enabling Shielded VM Secure Boot ensures only trusted software runs, significantly reducing the risk of attacks. To mitigate this risk, ensure Shielded VM Secure Boot is enabled on all GCP VM instances. Regularly review and update instance configurations to maintain a secure environment. Consider implementing automated checks to identify and remediate any instances where Secure Boot is disabled.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: Log in to GCP console Navigate to 'Compute Engine' and then 'VM instances' Click on the reported VM name Stop the VM by clicking on the 'STOP' button. Click the 'STOP' button on the confirmation dialogue Once the the VM has been stopped, click on the 'EDIT' button Under 'Shielded VM', enable 'Turn on Secure Boot' Click on 'Save' Click on 'START/RESUME' from the top menu.
