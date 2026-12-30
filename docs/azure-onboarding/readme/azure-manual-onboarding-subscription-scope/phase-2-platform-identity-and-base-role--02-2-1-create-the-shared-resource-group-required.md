# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Subscription Scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
Part: 2 of 4
### 2.1 Create the shared resource group (Required)

All Cortex-managed resources are provisioned in a single resource group so that cleanup can be performed using a single az group delete command.

```shell
az group create \
    --name "<RG_NAME>" \
    --location "<LOCATION>" \
    --tags managed_by=paloaltonetworks
```

Where:

* `<RG_NAME>` is your chosen resource group name (e.g. cortex-platform-rg)
* `<LOCATION>` is the Azure region where you want to create your resource group (e.g. eastus)

### 2.2 Create the Cortex-Platform-Base custom role (Required)

Module: Assets Discovery

The Cortex-Platform-Base custom role combines wide-read access and specific control-plane action permissions that Cortex needs for inventory, discovery, networking, and configuration retrieval.

