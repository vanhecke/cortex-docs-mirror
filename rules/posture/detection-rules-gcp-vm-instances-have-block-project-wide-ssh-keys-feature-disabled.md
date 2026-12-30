# GCP VM instances have block project-wide SSH keys feature disabled

ID: posture/detection-rules-gcp-vm-instances-have-block-project-wide-ssh-keys-feature-disabled
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP VM instances with the 'block project-wide SSH keys' feature disabled are vulnerable to unauthorized access. This misconfiguration allows attackers to leverage project-wide SSH keys, compromising all instances within the project if a key is stolen or leaked. The 'block project-wide SSH keys' feature in Google Compute Engine manages SSH key access to VM instances. Disabling this feature allows the use of project-wide SSH keys stored in Compute/Project-metadata. This simplifies key management but significantly increases the attack surface; compromise of a single project-wide key grants access to all instances. A successful attack could lead to complete compromise of all VM within the project, resulting in data breaches, service disruptions, and potential lateral movement within the GCP environment. Employing instance-specific SSH keys significantly limits the blast radius of a compromised key, making it a crucial security best practice. To mitigate this risk, enable the 'block project-wide SSH keys' feature on all GCP VM instances. Implement a robust SSH key management system using instance-specific keys and adhere to least privilege principles, rotating keys regularly and restricting access based on the principle of least privilege.

## Response

Login to GCP Portal Go to Computer Engine (Left Panel) Go to VM instances From the list of VMs, choose the reported VM Click on Edit button Under SSH Keys section, Check 'Block project-wide SSH keys' on the checkbox Click on Save
