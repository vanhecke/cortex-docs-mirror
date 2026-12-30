# The shell script for Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > The shell script for Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: For Azure outposts with your own app registration (BYOA): run this helper shell script to create the app registration and, optionally, the scanner managed identities, and retrieve their IDs for the ou
Part: 3 of 4

### Troubleshooting

The following sections cover the non-obvious, BYO-specific failures. Generic issues (`az` not installed, not logged in, etc.) are clear from the script's own error output.

**`does not resolve to any user or service principal in this Azure AD tenant`**

The GUID is well-formed but doesn't match anything in the current tenant. Either:

* You're logged into the wrong tenant, `az login --tenant <tenant-id>` and retry, or
* You pasted the wrong kind of GUID (for example, `client_id` instead of `object_id`, or a subscription, tenant, or managed-identity resource ID). Re-derive with the lookup commands in Usage.

**`Insufficient privileges` on `az ad app create`**

Tenant policy "Users can register applications = No". See Required permissions, the script cannot work around this.

**`Insufficient privileges` on `az ad app owner add`**

You're trying to add a service principal as Owner and lack the Application Administrator role. Either add a user instead, or have an Application Administrator run it for you. The script's `EXIT` trap will roll the app registration back so you can retry cleanly.

**`failed to grant 'Managed Identity Contributor' to TF runner` (Mode B)**

You lack User Access Administrator (or Owner) on the UAMI resource group or subscription, those are the only roles that can create role assignments. Either:

* Have a sub-Owner run the script, or
* Pre-grant the script-runner User Access Administrator on the (pre-created) UAMI resource group and use the least-privilege option in Required permissions.

The `EXIT` trap will roll back the UAMIs and app registration so you can retry cleanly.

**`failed to grant 'Managed Identity Operator' to BYO AppReg SP` (Mode B)**

Same root cause as above (missing User Access Administrator). Without this role grant, scans will later fail with `403 LinkedAuthorizationFailed` on `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action`, the script fails-fast here on purpose rather than leaving you to discover it at scan-time.

**`terraform apply` later fails with `Insufficient privileges` on FIC resources**

The Terraform-runner is not actually an Owner of the app registration. Verify and fix:

```sh
az ad app owner list --id <customer_app_client_id> --query "[].id" -o tsv
az ad app owner add  --id <customer_app_client_id> --owner-object-id <tf-runner-object-id>
```

**`terraform apply` later fails with `AuthorizationFailed` on UAMI write (Mode B)**

The Terraform-runner doesn't have Managed Identity Contributor on the UAMI resource group. Verify and fix:

```sh
RG_SCOPE="/subscriptions/<SUB>/resourceGroups/<RG>"
az role assignment list --assignee <tf-runner-object-id> --scope "$RG_SCOPE" -o table
az role assignment create \
  --assignee-object-id <tf-runner-object-id> \
  --assignee-principal-type {User|ServicePrincipal} \
  --role e40ec5ca-96e0-45a2-b4ff-59039f2c2b59 \
  --scope "$RG_SCOPE"
```

**`terraform plan` fails with `sign_in_audience must be 'AzureADMultipleOrgs'`**

The app registration was created single-tenant (for example, via the Portal with defaults). The `postcondition` in `data-azuread-customer.tf` blocks the plan. Recreate with this script (which defaults to multi-tenant):

```sh
./setup-byo-app-registration.sh --rollback --app-client-id <APP_ID>
./setup-byo-app-registration.sh --app-name <NAME> --tf-runner-object-id <GUID>
```

**`terraform plan` fails with `customer_sp_object_id ... is the SP of a different AppReg`**

You pasted the wrong service principal object ID into `tfvars`. The `postcondition` in `data-azuread-customer.tf` detects this. Get the correct one:

```sh
az ad sp show --id <customer_app_client_id> --query id -o tsv
```

**Scan tasks stuck in `error` with `403 LinkedAuthorizationFailed` (Mode B)**

The BYO app registration service principal is missing Managed Identity Operator on the UAMI resource group. This script grants it automatically in Mode B. If you created UAMIs manually (without `--add-uamis`), grant it yourself:

```sh
RG_SCOPE="/subscriptions/<SUB>/resourceGroups/<RG>"
az role assignment create \
  --assignee-object-id <customer_sp_object_id> \
  --assignee-principal-type ServicePrincipal \
  --role f1a07417-d97a-45cb-824c-7a7467783830 \
  --scope "$RG_SCOPE"
```

**Re-running with the same `--app-name` fails at `az ad app create`**

Display names must be unique per tenant. The script is not idempotent, use `--rollback` first, then re-run.

### Notes

The following notes describe security-relevant properties of what the script produces.

* No client secret is created. Auth from both Cortex (GCP service account) and Azure UAMIs into the app registration uses Federated Identity Credentials.
* The app registration is multi-tenant (`AzureADMultipleOrgs`). Required because it consents into the monitored tenant, which may be different from the home tenant.
* The Terraform runner becomes an Owner of only this one app registration, least privilege; it can manage credentials on this app registration but nothing else in the directory. With `--add-uamis`, the same principle applies to the UAMI resource group: Managed Identity Contributor is scoped to the single resource group.
* The script does not grant admin consent on the monitored tenant, that happens via the Cortex onboarding URL after `terraform apply`.
* The script does not request or grant any Microsoft Graph permissions on the app registration's home tenant. The app registration never authenticates to itself.
* Mode B resource-group handling: If the resource group already exists, it's reused as-is (the script only ensures it exists at the requested location). Rollback never deletes the resource group, only the UAMIs and role assignments it created.

## A sample shell script

You can use this sample `setup-byo-app-registration.sh` script as a basis to set up your own app registration for an Azure outpost.

> **Note:** **Important**! Because if you modify this script to suit your organization's needs, Palo Alto Networks won't be able to offer additional support.

