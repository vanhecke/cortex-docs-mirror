# Azure Activity Log retention should not be set to less than 365 days

ID: posture/detection-rules-azure-activity-log-retention-should-not-be-set-to-less-than-365-days
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Insufficient Azure Activity Log retention exposes organizations to significant security risks. Reducing the retention period below 365 days hinders incident response and investigation capabilities. The Azure Activity Log tracks crucial operational and security events within your Azure environment. Configuring a retention period shorter than 365 days severely limits the ability to investigate security incidents, compliance violations, or operational issues after they occur. Attackers could exploit this misconfiguration by remaining undetected for extended periods, potentially compromising sensitive data or systems before their actions are discovered. A short retention period directly impacts incident response and forensic analysis. Investigating security breaches or compliance violations becomes significantly more difficult, potentially delaying remediation and increasing the overall impact of the incident. Maintaining a 365-day retention period ensures sufficient time to detect, analyze, and respond to threats effectively. To mitigate this risk, ensure all Azure Log profiles maintain a minimum 365-day retention policy. Regularly review and update these settings to reflect evolving security requirements. Promptly address any alerts indicating a shorter retention period, increasing the retention duration to at least 365 days.

## Response

If a log profile already exists, you first must remove the existing log profile, and then create a log profile. Follow URL to create new log profile: https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log?tabs=cli#managing-legacy-log-profiles Make sure you set retention days to 365 or more days.
