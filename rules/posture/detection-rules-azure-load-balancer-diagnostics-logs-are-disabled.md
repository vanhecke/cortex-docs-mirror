# Azure Load Balancer diagnostics logs are disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_LOAD_BALANCER
Clouds: AZURE
FID: 60000240
FType: Azure Load Balancer diagnostics logs are disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-load-balancer-diagnostics-logs-are-disabled

## Description

Azure Load Balancers lacking enabled diagnostic logs present a significant security risk. Disabling these logs hinders monitoring and incident response capabilities, making it difficult to detect and respond to attacks or misconfigurations affecting load balancers. Diagnostic logs for Azure Load Balancers provide crucial information about health probes, alert events, and performance metrics. Without these logs, security professionals lack essential data for investigating suspicious activity or performance degradation. This lack of visibility increases the likelihood of successful attacks going undetected, potentially leading to data breaches or service disruptions. The impact of this misconfiguration includes delayed incident response, difficulty in troubleshooting performance issues, and reduced overall security posture. Enabled diagnostic logs are vital for proactive security monitoring and rapid response to threats. They provide the necessary context for investigating security events and ensuring the continuous availability and security of the load balancer. To mitigate this risk, ensure that diagnostic logs are enabled for all Azure Load Balancers. Configure diagnostic settings to stream logs to a storage account or Log Analytics workspace for analysis and monitoring. Regularly review these logs to identify and address any potential security issues or performance problems.

## Remediation

Manual steps: Azure Load Balancer - Manual remediation steps: Diagnostic logs is not supported for Azure Load Balancer which are in Basic SKU Please create new Load Balancer and selecting Standard SKU OR To upgrade Basic SKU Load Balancer to Standard SKU follow the steps provided in the link below, https://docs.microsoft.com/en-us/azure/load-balancer/upgrade-basic-standard For Azure Load Balancer Standard SKU follow below steps, Log in to the Azure portal. Navigate to 'Load Balancers', and select the reported load balancer from the list Select 'Diagnostic settings' under 'Monitoring' section Click on '+Add diagnostic setting' Specify a 'Diagnostic settings name', Under 'Category details' section, select the type of 'Log' that you want to enable Under section 'Destination details', If you select 'Send to Log Analytics', select the 'Subscription' and 'Log Analytics workspace' If you set 'Archive to storage account', select the 'Subscription', 'Storage account' and set the 'Retention (days)' If you set 'Stream to an event hub', select the 'Subscription', 'Event hub namespace', 'Event hub name' and set the 'Event hub policy name' Click on 'Save'
