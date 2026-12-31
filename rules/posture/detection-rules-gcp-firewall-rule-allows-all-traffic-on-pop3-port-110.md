# GCP Firewall rule allows all traffic on POP3 port (110)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000055
FType: GCP Firewall rule allows all traffic on POP3 port (110)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-pop3-port-110

## Description

Unrestricted inbound traffic on POP3 port 110 in GCP firewall rules presents a significant security risk. This misconfiguration exposes the system to potential attacks from untrusted IP addresses. GCP Firewall rules control network traffic to and from VMs. Allowing all inbound traffic on port 110, used by the POP3 email protocol, bypasses essential access controls. Attackers can exploit this to gain unauthorized access to email accounts, potentially leading to data breaches, credential theft, and further compromises of the organization’s network. The impact of this misconfiguration includes data breaches, email account compromise, and potential disruption of business operations. Restricting access to only trusted IP addresses significantly reduces the attack surface and protects sensitive data. This is a crucial security best practice for minimizing the risk of unauthorized access to email systems. Mitigate this risk by configuring GCP firewall rules to allow inbound traffic on port 110 only from explicitly defined, trusted IP addresses. Regularly review and update these rules to ensure that only necessary access is granted, and promptly revoke access for any untrusted or obsolete IP addresses.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
