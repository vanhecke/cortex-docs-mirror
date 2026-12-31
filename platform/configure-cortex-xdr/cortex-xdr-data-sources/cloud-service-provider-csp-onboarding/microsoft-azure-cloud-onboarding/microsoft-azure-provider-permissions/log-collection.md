# Log Collection permissions
> Review the Microsoft Azure Log Collection permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection

Conditional (opt-in). Deployed only when the customer enables Audit Logs. Routes Azure Activity Log (and at Tenant scope, Entra ID logs) to a Cortex XDR-owned Event Hub, read by a dedicated Audit UAMI.

The following table lists the roles and policies that Cortex XDR uses for Log Collection:

| Role or policy | Description | Created when |
|---|---|---|
| [Azure Event Hubs Data Receiver (Built-in role)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/azure-event-hubs-data-receiver-built-in-role.md) | Microsoft built-in Azure RBAC role granting receive access to messages in an Event Hub. | Audit Logs capability enabled. |
| [Storage Blob Data Contributor (Built-in role)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection/storage-blob-data-contributor-built-in-role.md) | Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. | Audit Logs capability enabled. |
