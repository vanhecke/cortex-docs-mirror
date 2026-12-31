# Azure Activity log alert for Create or update SQL server firewall rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000376
FType: Azure Activity log alert for Create or update SQL server firewall rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-or-update-sql-server-firewall-rule-does-not-exist

## Description

The absence of an activity log alert for SQL server firewall rule creation or updates prevents timely detection of unauthorized network access modifications. SQL server firewall rules control network access to database instances, crucial for data security. Without an alert for 'Create or update SQL server firewall rule', malicious actors could modify these rules to allow access from untrusted IPs, bypassing established network security controls. This misconfiguration could facilitate unauthorized data exfiltration or injection attacks against the SQL server. A lack of visibility into SQL server firewall rule changes directly increases the risk of data breaches and unauthorized access. Timely alerting is essential for rapid response to potential security incidents. Implementing alerts ensures that any modification, whether legitimate or malicious, is immediately flagged, allowing security teams to investigate and remediate promptly, thereby protecting sensitive data. To mitigate this misconfiguration, establish an activity log alert specifically for operations involving 'Create or update SQL server firewall rule'. Regularly review and validate the alert's configuration to ensure continuous monitoring and effective incident response capabilities.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create/Update server firewall rule (Microsoft.Sql/servers/firewallRules)' and Other fields you can set based on your custom settings. Click on Create
