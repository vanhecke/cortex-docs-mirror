# Reference: Summary of resources created

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Reference: Summary of resources created
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/reference-summary-of-resources-created
Products: cortex-cloud
### Identities

| Identity | Phase | Required |
| --- | --- | --- |
| Cortex Service Principal (already in your tenant from admin consent) | Prerequisites | Yes |
| User-Assigned Managed Identity (UAMI) for Audit Logs | Phase 4 (host sub) | Only if Audit Logs is enabled |

### Custom Roles

**Cortex-Platform-Base**
- Phase: Phase 2
- Module: BASE
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-AssetDiscovery-Data**
- Phase: Phase 2.4
- Module: BASE
- Defined At: (Root) MG scope
- Assigned At: Subscription (per child)
- Bound To: Cortex SP

**Cortex-DSPM**
- Phase: Phase 3.1
- Module: DSPM
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-DSPM-Data**
- Phase: Phase 3.1
- Module: DSPM
- Defined At: (Root) MG scope
- Assigned At: Subscription (per child)
- Bound To: Cortex SP

**Cortex-DSPM-RG**
- Phase: Phase 3.1
- Module: DSPM
- Defined At: (Root) MG scope
- Assigned At: Resource Group (per child)
- Bound To: Cortex SP

**Cortex-ADS**
- Phase: Phase 3.2
- Module: ADS
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-ADS-RG**
- Phase: Phase 3.2
- Module: ADS
- Defined At: (Root) MG scope
- Assigned At: Resource Group (per child)
- Bound To: Cortex SP

**Cortex-Registry**
- Phase: Phase 3.3
- Module: REGISTRY
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-Automation**
- Phase: Phase 3.4
- Module: AUTOMATION
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-Automation-Data**
- Phase: Phase 3.4
- Module: AUTOMATION
- Defined At: (Root) MG scope
- Assigned At: Subscription (per child)
- Bound To: Cortex SP

**Cortex-Serverless-Private**
- Phase: Phase 3.5
- Module: SERVERLESS
- Defined At: (Root) MG scope
- Assigned At: (Root) MG scope (once)
- Bound To: Cortex SP

**Cortex-KSPM**
- Phase: Phase 3.6
- Module: KSPM
- Defined At: (Root) MG scope
- Assigned At: Subscription (per child)
- Bound To: Cortex SP

### Role assignments (built-in Azure roles)

| Role | Phase | Module | Scope | Bound To |
| --- | --- | --- | --- | --- |
| Key Vault Crypto Service Encryption User | Phase 3.1 | DSPM | Subscription (per child) | Cortex SP |
| Storage Blob Data Contributor | Phase 4 | AUDIT LOGS | Storage Account (host sub) | UAMI |
| Azure Event Hubs Data Receiver | Phase 4 | AUDIT LOGS | Event Hubs Namespace (host sub) | UAMI |

### Federated credentials (workload identity federation)

| On | Granted To | Phase | Module |
| --- | --- | --- | --- |
| UAMI (host sub) | Cortex Collector Google Service Account | Phase 4 | AUDIT LOGS |

### Diagnostic Settings

| Setting | Scope | Phase | Module | Applies To |
| --- | --- | --- | --- | --- |
| CortexMonitorDiagnosticSettings | (Root) Management Group | Phase 4.10 | AUDIT LOGS | MG and Org |
| cortex-tenant-aad-logs | Tenant (`microsoft.aadiam`) | Phase 4.11 | AUDIT LOGS | Org only |

***

## Configuration values reference

Use the table below to record the IDs, names, and values generated during your manual onboarding setup. These values are used in the commands and configuration steps throughout this guide.

| Placeholder | Source | Value |
| --- | --- | --- |
| `<TENANT_ID>` | Your Azure AD tenant ID |  |
| `<MG_ID>` | Management Group name (MG onboarding) or tenant ID (Org onboarding - same as `<TENANT_ID>`) |  |
| `<HOST_SUBSCRIPTION_ID>` | One stable subscription under the (root) MG |  |
| `<CHILD_SUBSCRIPTION_ID>` | Each child sub processed in per-sub steps |  |
| `<RG_NAME>` | Resource group name |  |
| `<LOCATION>` | Azure region where all resources are created |  |
| `<PLATFORM_BASE_ROLE_NAME>` | Name of the platform base custom role |  |
| `<ASSET_DISCOVERY_DATA_ROLE_NAME>` | Name of the asset discovery data plane role |  |
| `<DSPM_ROLE_NAME>` | Name of the DSPM custom role |  |
| `<DSPM_DATA_ROLE_NAME>` | Name of the DSPM data plane role |  |
| `<DSPM_RG_ROLE_NAME>` | DSPM resource group name |  |
| `<ADS_ROLE_NAME>` | Name of the ADS custom role |  |
| `<ADS_RG_ROLE_NAME>` | ADS resource group name |  |
| `<ADS_GALLERY_NAME>` | ADS gallery name |  |
| `<REGISTRY_ROLE_NAME>` | Name of the registry scanning custom role |  |
| `<AUTOMATION_ROLE_NAME>` | Name of the automation custom role |  |
| `<AUTOMATION_DATA_ROLE_NAME>` | Name of the automation data plane role |  |
| `<SERVERLESS_PRIVATE_ROLE_NAME>` | Name of the private serverless scanning custom role |  |
| `<KSPM_ROLE_NAME>` | Name of the Kubernetes security custom role |  |
| `<AUDIT_UAMI_NAME>` | UAMI name |  |
| `<STORAGE_ACCOUNT_NAME>` | Storage account name |  |
| `<EH_NAMESPACE>` | Event Hub namespace name (globally unique) |  |
| `<EH_NAME>` | Event Hub name |  |
| `<EH_CONSUMER_GROUP>` | Event Hub consumer group |  |
| `<EH_NAMESPACE_AUTH_RULE>` | Event Hub namespace authorization rule name |  |
| `<CORTEX_OBJECT_ID>` | Cortex service principal object ID, obtained from the identifiers file |  |
| `<AUDIENCE>` | OIDC audience for the federated credential. Always `api://AzureADTokenExchange` for commercial Azure. |  |
| `<COLLECTOR_SA_UNIQUE_ID>` | ID of the Cortex Collector's Google service account. Obtained from the identifiers file. |  |
| `<COLLECTOR_ALLOWED_IPS>` | Comma-separated list of Cortex Collector egress IPs. Obtained from the identifiers file. |  |

***
