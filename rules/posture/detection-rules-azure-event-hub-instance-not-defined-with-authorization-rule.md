# Azure Event Hub Instance not defined with authorization rule
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_EVENT_HUB
Clouds: AZURE
FID: 60000993
FType: Azure Event Hub Instance not defined with authorization rule
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-event-hub-instance-not-defined-with-authorization-rule

## Description

Azure Event Hub Instances lacking defined authorization rules present a significant security risk. Unauthorized actors could gain access to sensitive event hub data and resources. Event Hubs, a fully managed, real-time data ingestion service, require authorization rules to control access. Without these rules, any entity, including malicious actors, can potentially read, write, or manage the Event Hub, leading to data breaches, manipulation, or service disruption. This misconfiguration bypasses intended access controls. The impact of this misconfiguration could be severe, ranging from data exfiltration and modification to complete service denial. Implementing the principle of least privilege ensures only authorized entities with necessary permissions can interact with the Event Hub. This strengthens the overall security posture. To mitigate this, ensure each Event Hub Instance has at least one authorization rule defined, granting only the necessary ‘Listen’ or ‘Send’ permissions to specific entities. Regularly review and update these rules to maintain a robust and up-to-date security posture.

## Remediation

Log in to the Azure portal Navigate to 'Event Hubs' Select the Event Hubs Namespace from the list which has the reported Event Hub instance. Click on 'Event Hubs' under 'Entities' section Click on the reported Event Hub instance Select 'Shared access policies' under 'Settings' section Click on '+Add' Enter 'Policy name' and the required access Click on 'Create'
