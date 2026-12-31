# GCP Firewall with Inbound rule overly permissive to All Traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000167
FType: GCP Firewall with Inbound rule overly permissive to All Traffic
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-with-inbound-rule-overly-permissive-to-all-traffic

## Description

Overly permissive inbound firewall rules on Google Cloud Platform (GCP) firewalls allow all inbound traffic from the public internet, creating significant security risks. This exposes all resources behind the firewall to unauthorized access attempts. The GCP firewall service manages network traffic flow, and its rules define which traffic is permitted or denied. A rule permitting all inbound traffic from any source ('all') bypasses all security controls, enabling attackers to easily scan for open ports, exploit known vulnerabilities, and gain unauthorized access to sensitive data and systems. Attackers could leverage this to perform reconnaissance, launch brute-force attacks, or deploy malware. Such misconfiguration could lead to data breaches, system compromises, and significant financial losses. Restricting inbound traffic to only necessary protocols and specific IP addresses prevents unauthorized access and significantly reduces the attack surface. This best practice limits the impact of potential exploits and ensures only legitimate traffic reaches the protected resources. To mitigate this, implement granular firewall rules, specifying allowed protocols, ports, and source IP addresses. Only allow inbound traffic absolutely necessary for legitimate operations. Regularly review and update firewall rules to reflect changing needs, and promptly remove any unnecessary permissions. Utilize 'deny all' as a default rule to block all unauthorized traffic.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed need to restrict all traffic, follow the instructions below: Login to GCP Console Go to VPC Network Go to the Firewall rules Click on the reported Firewall rule Click Edit Modify Source IP ranges to specific IP and modify Protocols and ports to specific protocol and port Click Save
