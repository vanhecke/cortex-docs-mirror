# OCI Default Security List of every VCN allows all traffic on SSH port (22)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_SECURITY_LIST
Clouds: OCI
FID: 60000461
FType: OCI Default Security List of every VCN allows all traffic on SSH port (22)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-default-security-list-of-every-vcn-allows-all-traffic-on-ssh-port-22

## Description

Unrestricted ingress access on port 22 for all Virtual Cloud Networks (VCNs) via default security lists presents a significant security risk. This allows unauthorized access to compute instances, potentially leading to data breaches or system compromise. The OCI default security list controls network traffic for all instances within a VCN. Allowing unrestricted inbound traffic on port 22, used by SSH, bypasses essential security controls. Attackers can exploit this misconfiguration to gain unauthorized access to servers, potentially pivoting to other systems within the network. The impact of this misconfiguration is severe, enabling attackers to remotely access and control servers without authentication. Restricting access to port 22 is critical for maintaining the confidentiality, integrity, and availability of systems and data. Implementing strong access controls reduces the attack surface and enhances overall security posture. To mitigate this risk, ensure that all default security lists explicitly deny inbound traffic on port 22, unless explicitly allowed for trusted IP addresses via more restrictive security lists. Regularly review and update security lists, applying the principle of least privilege. Employ strong passwords and multi-factor authentication for all SSH accounts.

## Remediation

Manual steps: OCI Networking Security List - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Go to section 'Security rules'. Navigate to Ingress Rules. If you want to add a rule, click Add Ingress Rules If you want to delete an existing rule, click the Actions icon (three dots), and then click Remove. If you wanted to edit an existing rule, click the Actions icon (three dots), and then click Edit.
