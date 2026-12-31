# Azure Event Hub Namespace having authorization rules except RootManageSharedAccessKey
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_EVENT_HUB_NAMESPACE
Clouds: AZURE
FID: 60000992
FType: Azure Event Hub Namespace having authorization rules except RootManageSharedAccessKey
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-event-hub-namespace-having-authorization-rules-except-rootmanagesharedaccesskey

## Description

Azure Event Hub namespaces with authorization rules beyond 'RootManageSharedAccessKey' present a significant security risk. This misconfiguration allows unauthorized access to all queues and topics within the namespace. Event Hub namespaces manage access to messaging entities via authorization rules. Using rules other than 'RootManageSharedAccessKey' grants broad access, bypassing granular control. Attackers exploiting this misconfiguration could read, write, or delete messages, leading to data breaches or service disruptions. The impact of this misconfiguration includes unauthorized data access, modification, or deletion. Maintaining only the 'RootManageSharedAccessKey' rule enforces a least-privilege model. This strengthens security by limiting potential damage from compromised credentials. To mitigate this, remove all authorization rules except 'RootManageSharedAccessKey' from your Event Hub namespaces. Implement fine-grained access control by creating authorization rules at the individual queue and topic level, granting only necessary permissions. Regularly review and revoke unnecessary rules.

## Remediation

Manual steps: Azure Event Hub Namespace - Manual remediation steps: Log in to the Azure portal Navigate to 'Event Hubs' dashboard Select the reported Event Hubs Namespace Select 'Shared access policies' under 'Settings' section Delete all other Shared access policy rules except 'RootManageSharedAccessKey'.
