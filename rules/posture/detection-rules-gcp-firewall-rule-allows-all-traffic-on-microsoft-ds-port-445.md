# GCP Firewall rule allows all traffic on Microsoft-DS port (445)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000057
FType: GCP Firewall rule allows all traffic on Microsoft-DS port (445)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-microsoft-ds-port-445

## Description

Unrestricted inbound traffic on Microsoft-DS port (445) in Google Cloud Platform (GCP) firewall rules presents a significant security risk. This misconfiguration exposes the network to potential attacks targeting the Server Message Block (SMB) protocol, used by the Microsoft-DS port. GCP firewall rules control network traffic into and out of Virtual Machines. By default, all inbound traffic should be blocked. Opening port 445 to all untrusted IPs without restrictions allows unauthorized access to file shares and other SMB services, potentially leading to data breaches, ransomware infections, or lateral movement within the network. The impact of this misconfiguration could be severe, ranging from unauthorized data access and exfiltration to complete system compromise. Restricting access to specific trusted IP addresses is crucial to minimize the attack surface and enhance security posture. A well-defined allowlist prevents malicious actors from exploiting the open port. To mitigate this risk, implement firewall rules that explicitly allow inbound traffic on port 445 only from known and trusted IP addresses. Regularly review and update these rules to reflect changes in network topology and security requirements. Consider implementing additional security measures like network segmentation and intrusion detection systems for enhanced protection.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
