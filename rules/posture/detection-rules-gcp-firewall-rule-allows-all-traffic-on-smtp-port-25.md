# GCP Firewall rule allows all traffic on SMTP port (25)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000066
FType: GCP Firewall rule allows all traffic on SMTP port (25)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-smtp-port-25

## Description

Unrestricted inbound SMTP traffic on GCP firewall rules poses a significant security risk. This misconfiguration allows any IP address to connect to the SMTP port (25), enabling potential attackers to send spam, conduct phishing campaigns, or exploit SMTP vulnerabilities for lateral movement within the network. The GCP firewall service manages network traffic flow. By default, it restricts inbound access to specific trusted IP addresses, but allowing all traffic on port 25 bypasses this crucial security control. This exposes the organization to various attacks, including email spoofing, malware distribution, and denial-of-service attacks targeting SMTP services. The impact of this misconfiguration is extensive, potentially leading to reputational damage, financial losses from spam filtering penalties, and compromised email accounts used for further malicious activities. Restricting access to only trusted IP addresses minimizes the attack surface and significantly reduces the risk of successful exploitation. To mitigate this risk, configure GCP firewall rules to allow inbound SMTP traffic only from explicitly defined trusted IP addresses. Regularly review and update these allowed IP addresses to ensure they remain accurate and reflect the organization's current network security posture.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
