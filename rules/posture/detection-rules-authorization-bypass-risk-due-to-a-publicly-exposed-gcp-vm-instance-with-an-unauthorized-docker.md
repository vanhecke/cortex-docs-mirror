# Authorization bypass risk due to a publicly exposed GCP VM instance with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001447
FType: Authorization bypass risk due to a publicly exposed GCP VM instance with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/authorization-bypass-risk-due-to-a-publicly-exposed-gcp-vm-instance-with-an-unauthorized-docker

## Description

Publicly exposed GCP VM instances with unauthorized 'docker run' permission via a Docker API vulnerability (CVE-2024-41110) pose a significant security risk. Attackers can exploit this vulnerability to bypass authorization, potentially gaining unauthorized access and escalating privileges within the affected container environment. Exploitation involves crafting malicious API requests targeting the exposed Docker daemon. Successful exploitation grants attackers complete control over the Docker environment, allowing them to deploy arbitrary containers, execute malicious code, and compromise the underlying VM. This risk is amplified by the VM's public exposure, significantly reducing the attacker's barrier to entry. Mitigation involves immediately restricting public access to the vulnerable VM instance. Implement appropriate firewall rules to deny all inbound traffic except for essential services. Update the Docker Engine to a version that addresses CVE-2024-41110. Regularly scan for vulnerabilities and promptly apply patches. Remediate the vulnerability by updating the Docker Engine. Restrict the ‘docker run’ permission to only authorized users. Implement robust network segmentation and regularly monitor for unauthorized access attempts. Consider using a dedicated, less-privileged user account for Docker operations.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported VM instance based on your business requirement by modifying VPC firewall rules to the trusted IP address, To modify VPC firewall rules, Login to GCP Console Go to 'VM instance' Identify the VM instance that you want to restrict access to Internet Update VPC firewall rule that allow Internet access (0.0.0.0/0) to trusted IP address Refer following links for detailed steps to modify VPC firewall rules, To list VPC firewall rules for a network interface of a VM instance https://cloud.google.com/firewall/docs/using-firewalls#listing-rules-vm To Update VPC firewall rules https://cloud.google.com/firewall/docs/using-firewalls#updating_firewall_rules NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-41110 Perform thorough backups of software configurations and data before applying updates Refer to given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-41110
