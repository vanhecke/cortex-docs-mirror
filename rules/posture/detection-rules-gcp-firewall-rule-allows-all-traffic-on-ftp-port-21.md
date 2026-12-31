# GCP Firewall rule allows all traffic on FTP port (21)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000067
FType: GCP Firewall rule allows all traffic on FTP port (21)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-ftp-port-21

## Description

Unrestricted inbound FTP access on GCP Firewall rules poses a significant security risk, allowing attackers to potentially compromise systems via brute-force attacks or exploit known FTP server vulnerabilities. This misconfiguration exposes the entire network to unauthorized access attempts. The GCP Firewall service manages network traffic flow. By default, all traffic is blocked unless explicitly allowed. Permitting all inbound traffic on port 21 (FTP) without restrictions bypasses this critical security control. Attackers can easily scan for and exploit this weakness, leading to data breaches, unauthorized data access, and system compromise. The impact of this misconfiguration could include data exfiltration, malware infections, and complete server takeover. Restricting access to only trusted IP addresses minimizes the attack surface and mitigates the risk of unauthorized access. This best practice ensures that only legitimate users can connect to the FTP server. To remediate, create new firewall rules that explicitly allow FTP access only from specific trusted IP addresses. Remove or modify existing rules permitting unrestricted inbound traffic on port 21. Regularly review and update firewall rules to reflect changing network requirements and security posture. Utilize least privilege principles when configuring network access controls.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
