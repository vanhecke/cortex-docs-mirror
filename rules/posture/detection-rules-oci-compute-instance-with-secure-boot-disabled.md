# OCI Compute Instance with Secure Boot disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPUTE_INSTANCE
Clouds: OCI
FID: 60001433
FType: OCI Compute Instance with Secure Boot disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-compute-instance-with-secure-boot-disabled

## Description

OCI Compute Instances with Secure Boot disabled represent a significant security risk. Disabling Secure Boot allows malicious actors to load unauthorized operating systems or bootloaders during startup. The OCI Compute service offers the Secure Boot setting, enabling the verification of boot components' authenticity. Disabling Secure Boot compromises this verification process, leaving the instance vulnerable to rootkits, malware, and unauthorized access during the boot sequence. Attackers could replace the legitimate operating system with a compromised one, gaining complete control over the instance and potentially accessing sensitive data. The impact of this misconfiguration could range from unauthorized access and data breaches to complete compromise of the instance. Maintaining Secure Boot protects system integrity by only allowing trusted software to load during startup. This mitigates a broad range of threats, bolstering overall security posture. To remediate, ensure Secure Boot is enabled on all OCI Compute Instances. Regularly audit instance configurations to detect and address any instances where Secure Boot is disabled. Implement a process for automatically enforcing Secure Boot during instance creation or updates.

## Remediation

Note: Secure Boot can only be enabled during resource creation. To fix this, you must terminate the reported instance and create a new one with Secure Boot enabled. Log in to the OCI Console. Switch to the Region of the reported resource from the Region drop-down in top-right corner. Type the reported compute instance name into the Search box at the top of the Console. Click on the reported compute instance from the search results. Under Actions, click 'Terminate' to terminate the instance (decide whether to permanently delete the instance's attached boot volume). To recreate the compute instance with Secure Boot enabled, navigate to the instance creation page. Click 'Create Instance'. In the 'Image and Shape' section, select an Image and Shape that support Shielded Instance configuration, indicated by the shield icon. In the 'Security' section, enable 'Shielded Instance', then activate the 'Secure Boot' toggle. Complete the remaining details as required. Click 'Create'.
