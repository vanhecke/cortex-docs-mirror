# GCP Firewall rule allows all traffic on DNS port (53)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000065
FType: GCP Firewall rule allows all traffic on DNS port (53)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-dns-port-53

## Description

Unrestricted inbound access on DNS port 53 within GCP firewall rules poses a significant security risk. This misconfiguration exposes the network to potential DNS amplification attacks and other exploitation attempts. The GCP firewall service manages network traffic flow into and out of VMs and other resources. By permitting all inbound traffic on port 53, organizations expose their DNS servers to unauthorized queries, potentially leading to denial-of-service (DoS) attacks or data exfiltration through DNS tunneling. Attackers can leverage this to amplify their attack power or bypass security measures. Such a misconfiguration can result in significant service disruptions, including network outages and data breaches. Restricting access to port 53 to only trusted IP addresses mitigates the risk of malicious activity and protects the integrity of the DNS infrastructure. This best practice ensures that only legitimate requests reach the DNS server. To remediate this, implement firewall rules that explicitly inbound traffic on port 53 only from trusted IP addresses. Regularly review and update these rules to reflect changes in network infrastructure and security requirements.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
