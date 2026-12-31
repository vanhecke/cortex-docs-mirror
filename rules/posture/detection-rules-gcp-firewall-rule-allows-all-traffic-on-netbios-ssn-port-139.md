# GCP Firewall rule allows all traffic on NetBIOS-SSN port (139)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000061
FType: GCP Firewall rule allows all traffic on NetBIOS-SSN port (139)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-netbios-ssn-port-139

## Description

Unrestricted inbound traffic on NetBIOS-SSN port (139) in Google Cloud Platform (GCP) firewall rules exposes systems to potential attacks. This misconfiguration allows unauthorized access from any IP address, significantly increasing the attack surface. The GCP firewall service manages network traffic filtering. By default, all inbound traffic is blocked. However, firewall rules permitting all inbound traffic on port 139 (NetBIOS-SSN) bypass this crucial security measure. This lack of restriction enables attackers to potentially exploit known vulnerabilities on systems listening on this port, leading to lateral movement and data breaches. The impact of this misconfiguration includes unauthorized access to network resources, potential data exfiltration, and complete system compromise. Restricting access to specific trusted IP addresses minimizes the risk of exploitation. This best practice ensures that only authorized entities can communicate with the services listening on this port. To mitigate this risk, implement firewall rules that explicitly allow access to port 139 only from trusted IP addresses. Regularly review and update firewall rules to reflect current network requirements. Consider using a least-privilege approach, only allowing necessary traffic.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
