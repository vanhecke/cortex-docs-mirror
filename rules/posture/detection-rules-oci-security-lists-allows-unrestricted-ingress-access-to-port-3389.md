# OCI security lists allows unrestricted ingress access to port 3389
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_SECURITY_LIST
Clouds: OCI
FID: 60000458
FType: OCI security lists allows unrestricted ingress access to port 3389
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-security-lists-allows-unrestricted-ingress-access-to-port-3389

## Description

Unrestricted inbound traffic on port 3389 in Oracle Cloud Infrastructure (OCI) security lists presents a significant security risk. This allows unauthorized access to the remote desktop protocol (RDP) on OCI Virtual Machines. OCI security lists control network traffic to and from virtual cloud networks (VCNs) and their resources. Failing to restrict inbound access on port 3389 exposes Virtual Machines to brute-force attacks and unauthorized remote access. Attackers can exploit this misconfiguration to gain control of the Virtual Machine, potentially leading to data breaches, lateral movement within the environment, and further compromise. The impact of this misconfiguration includes unauthorized access to sensitive data and systems, disruption of services, and potential financial loss. Restricting access to port 3389 minimizes the attack surface and protects against unauthorized RDP connections. Limiting access improves security posture and reduces the likelihood of successful attacks. To mitigate this, implement granular security list rules that only permit RDP access from specific, trusted IP addresses. Regularly review and update these rules. Consider using jump servers or bastion hosts for secure remote access to Virtual Machines instead of directly exposing port 3389. Employ multi-factor authentication (MFA) for all RDP connections to enhance security.

## Remediation

Manual steps: OCI Networking Security List - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Go to section 'Security rules'. Navigate to Ingress Rules. If you want to add a rule, click Add Ingress Rules If you want to delete an existing rule, click the Actions icon (three dots), and then click Remove. If you wanted to edit an existing rule, click the Actions icon (three dots), and then click Edit.
