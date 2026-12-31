# Azure Monitoring log profile is not configured to export activity logs
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000411
FType: Azure Monitoring log profile is not configured to export activity logs
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-monitoring-log-profile-is-not-configured-to-export-activity-logs

## Description

Critical security events may not be logged or retained without proper Azure Activity Log profile configuration, hindering security posture and incident response capabilities. Azure Activity Logs record subscription-level events, including administrative actions, service health, and resource changes. Without an active Log Profile, these crucial logs are not exported to a designated storage account or security information and event management solution, making it impossible to detect unauthorized activities, breaches, or misconfigurations. Attackers could operate undetected, modifying resources or accessing sensitive data without leaving an auditable trail. The misconfiguration of log profiles leads to a significant blind spot in an organization's security monitoring capabilities. Without comprehensive activity logs, investigating security incidents becomes challenging, if not impossible. This impedes forensic analysis, compliance adherence, and timely threat detection, potentially resulting in prolonged breaches, data exfiltration, or unauthorized resource manipulation. To mitigate this, ensure at least one Azure Monitoring Log Profile is configured to export all activity log categories to a secure, long-term storage solution. Configure appropriate retention policies for these logs to meet compliance requirements and support extended forensic investigations.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: To create a new log profile (Export to a storage account) use following command: az monitor log-profiles create --name <NAME_OF_LOGPROFILE> --location <LOCATION> --locations <LOCATIONS_LIST> --categories "Delete" "Write" "Action" --enabled true --days <RETENTION_IN_DAYS> --storage-account-id "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUPNAME>/providers/Microsoft.Storage/storageAccounts/<STORAGE_ACCOUNT_NAME>" OR To create a new log profile (Export to an event hub) use following command: az monitor log-profiles create --name <NAME_OF_LOGPROFILE> --location <LOCATION> --locations <LOCATIONS_LIST> --categories "Delete" "Write" "Action" --enabled true --days <RETENTION_IN_DAYS> --service-bus-rule-id "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUPNAME>/providers/Microsoft.EventHub/namespaces/<EVENTHUB_NAMESPACENAME>/authorizationrules/RootManageSharedAccessKey" NOTE: Make sure before referring Storage Account or Eventhub in above CLI commands, you have already created Storage Account or Eventhub as per your requirements.
