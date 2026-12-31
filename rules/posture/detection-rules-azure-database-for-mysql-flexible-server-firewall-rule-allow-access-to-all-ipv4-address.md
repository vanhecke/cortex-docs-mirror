# Azure Database for MySQL flexible server firewall rule allow access to all IPv4 address
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MY_SQL_FLEXIBLE_SERVER
Clouds: AZURE
FID: 60000991
FType: Azure Database for MySQL flexible server firewall rule allow access to all IPv4 address
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-database-for-mysql-flexible-server-firewall-rule-allow-access-to-all-ipv4-address

## Description

Azure Database for MySQL flexible servers with firewall rules permitting access from all IPv4 addresses are misconfigured, increasing the attack surface. Azure Database for MySQL flexible servers utilize firewall rules to control network access. A rule allowing access from 0.0.0.0 to 255.255.255.255 grants unrestricted internet access. This exposes the database to unauthorized connections and potential data breaches, ranging from data exfiltration to complete server compromise by malicious actors. The impact of this misconfiguration is significant, potentially leading to data loss, service disruption, and regulatory non-compliance. Restricting access enhances security by limiting potential entry points for attackers, reducing the risk of successful exploits. Only trusted IP addresses should be allowed. Implement least privilege by creating firewall rules allowing access only from specific, trusted IP addresses or IP ranges. Regularly review and update these rules to reflect changes in network infrastructure and application requirements. Monitor for unauthorized access attempts and suspicious activity.

## Remediation

Manual steps: Azure MySQL Flexible Server - Manual remediation steps: Log in to Azure Portal Navigate to Azure Database for MySQL flexible servers dashboard Click on reported MySQL server Under 'Settings', click on 'Networking'. Under 'Firewall rules' section, delete the rule which has 'Start IP' as 0.0.0.0 and 'End IP' as 255.255.255.255. Add specific IPs as per your business requirement. Click on 'Save' NOTE: These settings take effect immediately after they're applied. You might experience connection loss if you don't meet the requirements for each setting.
