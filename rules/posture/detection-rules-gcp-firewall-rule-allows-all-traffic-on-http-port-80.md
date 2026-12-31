# GCP Firewall rule allows all traffic on HTTP port (80)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000062
FType: GCP Firewall rule allows all traffic on HTTP port (80)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-http-port-80

## Description

Unrestricted inbound HTTP traffic (port 80) on Google Cloud Platform (GCP) firewall rules presents a significant security risk. This exposes applications accessible via port 80 to attacks from untrusted IP addresses, potentially leading to unauthorized access and data breaches. GCP firewall rules control network traffic to and from Virtual Machines. A firewall rule permitting all inbound traffic on port 80 bypasses essential security controls. Attackers could exploit this misconfiguration to launch various attacks, including denial-of-service (DoS) attempts, data exfiltration, and malware injection. The impact of this misconfiguration includes increased vulnerability to attacks, potential data breaches, and service disruptions. Restricting HTTP access to only trusted IP addresses minimizes the attack surface and improves overall security posture. This ensures that only authorized entities can access the application. To mitigate this risk, implement firewall rules that explicitly allow inbound HTTP traffic only from trusted IP addresses. Regularly review and update these rules to reflect changes in your network environment. Consider using more secure protocols like HTTPS (port 443) wherever possible.

## Remediation

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
