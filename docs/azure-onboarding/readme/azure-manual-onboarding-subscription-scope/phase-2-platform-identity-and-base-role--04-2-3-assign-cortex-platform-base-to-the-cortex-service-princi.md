# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Subscription Scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
Part: 4 of 4

Where:

* `<PLATFORM_BASE_ROLE_NAME>` is your chosen role name (e.g. Cortex-Platform-Base)
* `<SUBSCRIPTION_ID>` is your subscription ID

> **Note:** **Note:** If you did not enable Serverless Functions Scanning in the Azure onboarding wizard, you can remove `Microsoft.Web/sites/publishxml/action` from the `Actions` list before you create the role. This permission is used only for serverless scanning.

### 2.3 Assign Cortex-Platform-Base to the Cortex service principal (required)

```shell
az role assignment create \
    --role "<PLATFORM_BASE_ROLE_NAME>" \
    --assignee-object-id "<CORTEX_OBJECT_ID>" \
    --assignee-principal-type ServicePrincipal \
    --scope "/subscriptions/<SUBSCRIPTION_ID>"
```

Where:

* `<PLATFORM_BASE_ROLE_NAME>` is your chosen role name (e.g. Cortex-Platform-Base)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID, obtained from the identifiers file
* `<SUBSCRIPTION_ID>` is your subscription ID
