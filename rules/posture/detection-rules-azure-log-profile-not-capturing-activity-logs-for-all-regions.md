# Azure log profile not capturing activity logs for all regions
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_LOG_PROFILE
Clouds: AZURE
FID: 60000398
FType: Azure log profile not capturing activity logs for all regions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-log-profile-not-capturing-activity-logs-for-all-regions

## Description

Azure log profiles failing to capture activity logs from all regions present a significant security risk. Incomplete logging hinders comprehensive security monitoring and incident response capabilities. The policy assesses Azure log profiles, specifically their configuration regarding activity log capture across all supported regions. A misconfiguration where logs aren't collected from all regions leaves a blind spot, potentially masking malicious activity originating from unexpected or less frequently monitored locations. Attackers could exploit this gap to remain undetected, compromising sensitive data or resources. The impact of this misconfiguration includes reduced visibility into potential security breaches. Complete logging across all regions is crucial for effective threat detection, forensic analysis, and regulatory compliance. Comprehensive logging enables security professionals to identify and respond to incidents rapidly, minimizing potential damage. To mitigate this risk, ensure all Azure log profiles are configured to capture activity logs from all supported regions. Regularly review and update log profile configurations, adding new regions as they become available. Utilize centralized log management and analysis tools to aggregate and monitor logs effectively.

## Remediation

Execute the command to check the number of regions present on the account: az account list-locations --query '[*].name' grep -P 'w+' wc -l Execute the command to check the number of regions added to the log profile: az monitor log-profiles list --query '[*].locations' grep -P 'w+' wc -l In case there is a difference in the count of regions from step 1 and step 2, Execute the command to list all regions az account list-locations --query '[*].name' Use the listed regions from step 3 and Update the Legacy Log profiles activity logs for all regions by following the below URL: https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log?tabs=cli#managing-legacy-log-profiles
