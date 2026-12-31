# Azure Activity log alert for Delete SQL server firewall rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000380
FType: Azure Activity log alert for Delete SQL server firewall rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-sql-server-firewall-rule-does-not-exist

## Description

Unmonitored deletion of SQL server firewall rules represents a significant security misconfiguration, leaving critical database access changes undetected. Activity log alerts provide crucial visibility into management plane operations, including changes to network security configurations. Without an alert for 'Delete SQL server firewall rule' events, malicious actors could remove existing firewall restrictions, such as those limiting access to trusted IPs, opening the SQL server to a wider attack surface. This misconfiguration could facilitate unauthorized access, data exfiltration, or denial of service by allowing untrusted IPs to connect directly to the database. The impact of this misconfiguration includes a significantly delayed response to security incidents involving database access. Attackers could gain persistent access to sensitive data or manipulate database contents undetected for extended periods. Establishing activity log alerts is a fundamental best practice for maintaining a strong security posture, ensuring immediate notification of critical security boundary changes. To mitigate this risk, security teams should implement an activity log alert specifically configured to trigger upon SQL server firewall rule deletion events. This proactive monitoring ensures prompt detection of unauthorized firewall rule deletions, enabling rapid investigation and remediation to protect sensitive SQL server data from potential compromise.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete server firewall rule (Microsoft.Sql/servers/firewallRules)' and Other fields you can set based on your custom settings. Click on Create
