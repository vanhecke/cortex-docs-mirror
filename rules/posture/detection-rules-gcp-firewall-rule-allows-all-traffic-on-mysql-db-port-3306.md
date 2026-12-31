# GCP Firewall rule allows all traffic on MySQL DB port (3306)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000056
FType: GCP Firewall rule allows all traffic on MySQL DB port (3306)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-allows-all-traffic-on-mysql-db-port-3306

## Description

GCP firewall rules permitting all inbound traffic on MySQL port 3306 pose a significant security risk. This misconfiguration exposes the database to unauthorized access from any IP address, increasing the likelihood of data breaches and compromise. The GCP firewall service manages network traffic filtering for Virtual Machines. By default, all inbound traffic is blocked. However, a firewall rule allowing all inbound traffic on port 3306 bypasses this protection. Untrusted IPs can connect to the database, potentially leading to data exfiltration, unauthorized modifications, or denial-of-service attacks. The impact of this misconfiguration includes data loss, service disruption, and reputational damage. Restricting access to authorized IPs only minimizes the attack surface, protecting sensitive data and ensuring service availability. This is a critical security best practice. To mitigate this risk, create firewall rules that explicitly allow inbound traffic on port 3306 only from trusted IP addresses or CIDR blocks. Regularly review and update these rules as needed, ensuring only necessary access is granted. Consider using least privilege principles to further enhance security.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
