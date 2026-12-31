# Azure Virtual Desktop workspace diagnostic log is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_DESKTOP_WORKSPACE
Clouds: AZURE
FID: 60000996
FType: Azure Virtual Desktop workspace diagnostic log is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-desktop-workspace-diagnostic-log-is-disabled

## Description

Disabled diagnostic logging on Azure Virtual Desktop workspaces presents a significant security risk. This misconfiguration hinders the ability to monitor activity, detect anomalies, and respond effectively to security incidents. Azure Virtual Desktop diagnostic logs provide crucial information for troubleshooting and security monitoring of virtual desktops and applications. Disabling these logs prevents detection of malicious activity such as unauthorized access, data exfiltration, or malware infections. Lack of logging makes incident response and remediation significantly more difficult, increasing the potential impact of a successful attack. The impact of this misconfiguration includes reduced visibility into workspace activity, impaired incident response capabilities, and difficulty meeting compliance requirements. Enabling diagnostic logs provides critical audit trails, enhancing security posture and facilitating efficient troubleshooting. This best practice ensures that suspicious behavior can be quickly identified and addressed. To mitigate this risk, enable diagnostic logs for all Azure Virtual Desktop workspaces. Configure log storage appropriately, ensuring sufficient retention periods and appropriate access controls.

## Remediation

Manual steps: Azure Virtual Desktop Workspace - Manual remediation steps: Log in to Azure Portal and search for 'Azure Virtual Desktop' Select 'Azure Virtual Desktop' Under 'Manage' select 'Workspaces' Select the reported Workspace Under 'Monitoring' select 'Diagnostic settings' Under Diagnostic settings tab. Click on '+ Add diagnostic setting' to create a new Diagnostic Setting Specify a 'Diagnostic settings name' Under section 'Categories', select the type of log that you want to enable Under section 'Destination details' If you select 'Send to Log Analytics', select the 'Subscription' and 'Log Analytics workspace' If you set 'Archive to storage account', select the 'Subscription' and 'Storage account' If you set 'Stream to an event hub', select the 'Subscription', 'Event hub namespace', 'Event hub name' and set the 'Event hub policy name' Click on 'Save'
