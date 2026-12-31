# OCI Network Security Group allows all traffic on RDP port (3389)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_NSG
Clouds: OCI
FID: 60000460
FType: OCI Network Security Group allows all traffic on RDP port (3389)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-network-security-group-allows-all-traffic-on-rdp-port-3389

## Description

Unrestricted inbound traffic on port 3389 (RDP) in Oracle Cloud Infrastructure (OCI) security groups poses a significant security risk. This allows unauthorized access to compute instances, potentially leading to data breaches, lateral movement within the environment, and complete system compromise. OCI Security Groups control network access to Virtual Machines. By default, all traffic is denied. Opening port 3389 without restrictions exposes all instances associated with that security group to brute-force attacks and unauthorized remote access. Attackers can leverage this misconfiguration to gain control of the system and subsequently deploy malware or exfiltrate sensitive data. The impact of this misconfiguration includes unauthorized access to sensitive data, disruption of services, and potential financial losses. Implementing restricted access mitigates the risk of successful attacks, ensuring only authorized users can access the system through approved means, such as VPN or bastion hosts. To remediate, restrict inbound access on port 3389 to only trusted IP addresses or ranges. Implement multi-factor authentication (MFA) for RDP access. Regularly review and update security group rules, removing any unnecessary or overly permissive configurations. Consider using a jump box or bastion host for secure remote access to Virtual Machines.

## Remediation

Manual steps: OCI Networking NSG - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Under Resources, click Security Rules If you want to add a rule, click Add Rules If you want to delete an existing rule, click the Actions icon (three dots), and then click Remove. If you wanted to edit an existing rule, click the Actions icon (three dots), and then click Edit.
