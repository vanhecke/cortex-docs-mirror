# GCP Firewall rule allows all traffic on RDP port (3389)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000058
FType: GCP Firewall rule allows all traffic on RDP port (3389)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-rdp-port-3389

## Description

Unrestricted inbound traffic on RDP port 3389 in Google Cloud Platform (GCP) firewall rules presents a significant security risk. This misconfiguration exposes resources to brute-force attacks and unauthorized access attempts from any IP address. The GCP firewall service manages network traffic access to resources. By default, all inbound traffic is blocked. However, explicitly allowing all traffic on port 3389 bypasses this crucial security control. Attackers can easily scan for this open port and launch automated attacks to compromise the Virtual Machines. The impact of this misconfiguration is severe, potentially leading to data breaches, unauthorized access to sensitive information, and complete system compromise. Restricting access to only trusted IP addresses significantly reduces the attack surface, minimizing the likelihood of successful intrusions. To mitigate this risk, configure GCP firewall rules to allow inbound traffic on port 3389 only from explicitly defined trusted IP addresses. Regularly review and update these rules, removing any unnecessary entries or outdated IP addresses. Employ multi-factor authentication and strong passwords to further enhance security.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
