# GCP VM instance with Shielded VM features disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000431
FType: GCP VM instance with Shielded VM features disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-with-shielded-vm-features-disabled

## Description

GCP VM instances lacking enabled Shielded VM features represent a significant security risk. Shielded VM features protect against rootkits and bootkits by verifying the integrity of the boot process. Shielded VMs leverage a virtual trusted platform module (vTPM) and Google's Certificate Authority to ensure firmware authenticity and prevent unauthorized modifications. Disabling these protections exposes instances to attacks compromising the boot process, potentially leading to complete system compromise and data breaches. An attacker could inject malicious code during boot, gaining unauthorized access and control. The impact of this misconfiguration is severe, enabling attackers to bypass standard security controls and gain persistent access to the compromised VM. Maintaining the integrity of the boot process is crucial for overall system security. Enabling Shielded VM features strengthens the security posture, mitigating the risk of sophisticated boot-level attacks. To remediate, ensure all supported GCP VM instances have Shielded VM features enabled. Regularly audit instance configurations to identify and address any instances where these features are disabled.

## Remediation

Log in to GCP console Navigate VM instances page STOP the reported VM instance before editing the instance NOTE: Before stoping the instance, Check the VM instance operational requirement. After the instance stops, click 'EDIT' In the Shielded VM section, select 'Turn on vTPM' and 'Turn on Integrity Monitoring'. Optionally, if you do not use any custom or unsigned drivers on the instance, also select 'Turn on Secure Boot'. Click on 'Save' and then START the instance.
