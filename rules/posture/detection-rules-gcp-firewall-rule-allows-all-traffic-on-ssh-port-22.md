# GCP Firewall rule allows all traffic on SSH port (22)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000060
FType: GCP Firewall rule allows all traffic on SSH port (22)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-ssh-port-22

## Description

Unrestricted inbound SSH access on port 22 across all GCP firewall rules presents a significant security risk. This misconfiguration exposes all Virtual Machines to potential brute-force attacks and unauthorized access attempts from untrusted IP addresses. The GCP Firewall service manages network ingress and egress rules for Virtual Machines. By allowing all traffic on port 22, organizations expose their infrastructure to attackers who can scan for vulnerable instances and attempt to compromise them. Successful exploitation could lead to data breaches, system control, and lateral movement within the network. A compromised Virtual Machine can have severe consequences, including data theft, service disruption, and reputational damage. Restricting SSH access to only trusted IP addresses mitigates the risk of unauthorized access and improves overall network security posture. This best practice reduces the attack surface and limits the potential impact of a successful attack. To remediate this misconfiguration, create firewall rules that explicitly allow SSH access only from a pre-defined list of trusted IP addresses. Regularly review and update this list, removing any IP addresses no longer needing access. Consider using SSH keys for authentication instead of passwords to further enhance security.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
