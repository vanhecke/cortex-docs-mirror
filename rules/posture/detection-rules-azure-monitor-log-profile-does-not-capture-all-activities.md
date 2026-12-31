# Azure Monitor log profile does not capture all activities
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_LOG_PROFILE
Clouds: AZURE
FID: 60000407
FType: Azure Monitor log profile does not capture all activities
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-monitor-log-profile-does-not-capture-all-activities

## Description

Azure Monitor log profiles failing to capture all activities present a significant security risk. Incomplete logging hinders threat detection and incident response, leaving critical events unmonitored. The Azure Monitor service allows configuring log profiles to specify which activity log categories are exported. Failing to include 'Write', 'Delete', and 'Action' categories leaves gaps in the audit trail. Attackers could exploit this by performing malicious actions without leaving detectable traces within the logs. This lack of comprehensive logging impedes security investigations and incident response efforts. A misconfiguration resulting in incomplete logging exposes the environment to undetected attacks, data breaches, and regulatory non-compliance. Comprehensive logging provides a complete record of all management plane activities, enabling timely detection of suspicious behavior and facilitating thorough incident response. This ensures accountability and aids in meeting compliance requirements. To mitigate this, ensure all Azure Monitor log profiles include 'Write', 'Delete', and 'Action' categories. Regularly review and update log profiles to reflect evolving security needs. Consider enabling diagnostic settings for relevant resources to capture more granular operational data, supplementing activity log data for a holistic view.

## Remediation

On the Azure Portal, there is no provision to check or set categories. However, when a log profile is created using the Azure Portal, Write, Delete and Action categories are set by default. Log profile activities can be set only through CLI using REST API and CLI is: To list the Log profile run, az monitor log-profiles list Note the name of reported log profile and replace it with <LOG_PROFILE_NAME> in below command: az account get-access-token --query "{subscription:subscription,accessToken:accessToken}" --out tsv | xargs -L1 bash -c 'curl -X GET -H "Authorization: Bearer $1" -H "Content-Type: application/json" https://management.azure.com/subscriptions/$0/providers/microsoft.insights/logprofiles/<LOG_PROFILE_NAME>?api-version=2016-03-01' | jq Copy the JSON output and save it as 'input.json' file. Edit the saved 'input.json' file to add all activities 'Write', 'Delete' and 'Action' in categories JSON array section. Run below command taking 'input.json' as input file, az account get-access-token --query "{subscription:subscription,accessToken:accessToken}" --out tsv | xargs -L1 bash -c 'curl -X PUT -H "Authorization: Bearer $1" -H "Content-Type: application/json" https://management.azure.com/subscriptions/$0/providers/microsoft.insights/logprofiles/<LOG_PROFILE_NAME>?api-version=2016-03-01 -d@"input.json"' NOTE: To run all above CLIs you have to be configured with Azure subscription and accessToken locally. And these CLI commands require 'microsoft.insights/logprofiles/*' permission.
