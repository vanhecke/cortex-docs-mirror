# OCI security group allows unrestricted ingress access to port 22
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_NSG
Clouds: OCI
FID: 60000459
FType: OCI security group allows unrestricted ingress access to port 22
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-security-group-allows-unrestricted-ingress-access-to-port-22

## Description

Unrestricted inbound access on port 22 for Oracle Cloud Infrastructure (OCI) security groups presents a significant security risk. This allows unauthorized connections to Virtual Machines, potentially leading to system compromise. The OCI security group acts as a virtual firewall, controlling network traffic to Virtual Machines. Improperly configured security group rules, permitting unrestricted ingress on port 22 (SSH), bypasses essential access controls. Attackers can easily scan for open port 22 and attempt brute-force attacks or exploit known vulnerabilities to gain unauthorized access. A successful compromise could lead to data breaches, ransomware attacks, and complete server control. Restricting access to port 22 only to trusted IP addresses or specific security lists is crucial to mitigate the risk of unauthorized access and maintain system integrity. To remediate this misconfiguration, implement granular security group rules that restrict inbound traffic on port 22 to only trusted IP addresses or Virtual Machine instances. Regularly review and update security group rules to revoke unnecessary access. Employ strong passwords and multi-factor authentication for all accounts accessing Virtual Machines via SSH.

## Remediation

Manual steps: OCI Networking NSG - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Under Resources, click Security Rules If you want to add a rule, click Add Rules If you want to delete an existing rule, click the Actions icon (three dots), and then click Remove. If you wanted to edit an existing rule, click the Actions icon (three dots), and then click Edit.
