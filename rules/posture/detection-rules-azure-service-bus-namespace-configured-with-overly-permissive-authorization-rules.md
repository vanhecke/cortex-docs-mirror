# Azure Service bus namespace configured with overly permissive authorization rules
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SERVICE_BUS_NAMESPACE
Clouds: AZURE
FID: 60000651
FType: Azure Service bus namespace configured with overly permissive authorization rules
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-service-bus-namespace-configured-with-overly-permissive-authorization-rules

## Description

Azure Service Bus namespaces with overly permissive authorization rules pose a significant security risk, allowing unauthorized access to sensitive data. Azure Service Bus namespaces utilize authorization rules to control access to queues and topics. A namespace-level rule granting 'RootManageSharedAccessKey' access to all entities allows any entity with that key complete control. This misconfiguration creates a broad attack surface, enabling attackers to potentially read, write, and delete messages across all queues and topics within the namespace. The impact of this misconfiguration is extensive data breaches, unauthorized message manipulation, and service disruption. Following the principle of least privilege significantly reduces the impact of a compromised credential. Limiting access to only specific queues and topics ensures that even if a credential is compromised, the attacker's access is restricted. To mitigate this risk, remove all namespace-level authorization rules except 'RootManageSharedAccessKey'. Instead, create fine-grained authorization rules at the individual queue and topic levels, granting only the necessary permissions ('Send', 'Listen', 'Manage') to each entity. Regularly review and revoke any unnecessary access policies. Monitor for unauthorized access attempts targeting Service Bus resources.

## Remediation

Log in to the Azure Portal Go to Service Bus Select the reported Service bus namespace Click on 'Shared access policies' under 'Settings' Select and remove all authorization rules except RootManageSharedAccessKey.
