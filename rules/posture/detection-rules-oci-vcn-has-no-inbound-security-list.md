# OCI VCN has no inbound security list
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_SECURITY_LIST
Clouds: OCI
FID: 60000489
FType: OCI VCN has no inbound security list
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-vcn-has-no-inbound-security-list

## Description

Oracle Cloud Infrastructure (OCI) Virtual Cloud Networks (VCNs) not configured with inbound security list could allow unauthorized inbound network traffic, as there is no defined rules governing incoming traffic to resources within the VCN. This exposes instances within the VCN to potential attacks and data breaches. The OCI VCN security list controls inbound and outbound network traffic. Without properly configured ingress rules, untrusted IP addresses can freely connect to instances within the VCN. This misconfiguration allows attackers to scan for and exploit vulnerabilities, leading to unauthorized access, data exfiltration, and system compromise. An attacker can exploit this misconfiguration to gain unauthorized access to sensitive data and resources hosted within the affected VCN. This can result in significant financial losses, reputational damage, and regulatory non-compliance. Implementing strong ingress rules is crucial for limiting network access and protecting valuable resources. To mitigate this, configure appropriate ingress rules within each VCN security list. These rules should explicitly define allowed sources ('IP addresses', 'CIDR blocks') and associated ports and protocols for inbound traffic. Regularly review and update these rules to ensure they reflect current security needs and remove any unnecessary access.

## Remediation

Manual steps: OCI Networking Security List - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Go to section 'Security rules'. Navigate to Ingress Rules. Click on Add Ingress Rules (To add ingress rules appropriately in the pop up). Click on Add Ingress Rules.
