# Azure Event Hubs Data Receiver (Built-in role)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Log Collection permissions > Azure Event Hubs Data Receiver (Built-in role)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Azure Event Hubs Data Receiver (Built-in role) in the Log Collection capability.

Microsoft built-in Azure RBAC role granting receive access to messages in an Event Hub. Permissions are maintained and documented by Microsoft, and are not listed here.

|  |  |
| --- | --- |
| Created when | Audit Logs capability enabled. |
| Assigned to | Customer-owned Audit UAMI cortexAuditUAMI-{suffix}. |
| Assignment scope | The Cortex XSIAM-created Event Hub Namespace CortexEventHubNamespace-{suffix} only. No access to any customer-owned Event Hub. |
| Used by | Cortex XSIAM, to read Activity Log (and at Tenant scope, Entra ID log) events from the Cortex XSIAM-owned Event Hub. Cortex XSIAM authenticates as the Audit UAMI via Workload Identity Federation. |
