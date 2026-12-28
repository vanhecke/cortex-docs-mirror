---
tags:
  - cortex-cloud
---

# Phase 5: Complete the Azure onboarding wizard in Cortex

To complete the onboarding process, return to the Azure onboarding wizard in Cortex. Provide the following mandatory and optional values back to Cortex in the Azure onboarding wizard.

### 5.1 Enter the Azure details in Cortex

After you have completed phases 2-4 to create the required Azure resources, you return to the Azure onboarding wizard in Cortex. To connect your Azure environment to Cortex, you must provide your Azure details. You can complete this using one of the two methods below:

* **Automated upload:** Quickly populate all required fields by dragging and dropping your JSON identifiers file directly into the wizard.
* **Manual configuration:** Manually input your Azure IDs into the corresponding text fields.

#### 5.1.2 Automated upload

To use the automated upload option, you must first populate the fields in the “manual\_details” section of the identifiers JSON file with the values from your Azure environment.

1. Locate the `azure-identifiers-.json` file that you downloaded in step 1.2.
2. Open the file in a local text editor and populate the fields in the “manual\_details” section.
3. Drag and drop the file directly into the Azure onboarding wizard.
4. Verify that the fields in the Global Identifiers and Managed Identity sections are populated.

#### 5.1.3 Manual configuration

If you have not populated your JSON identifiers file, or prefer to enter details manually, follow these steps:

1. In the Azure onboarding wizard, in Global Identifiers, enter the relevant Azure IDs.
2. In Managed Identity, enter the required details.

***

### 5.2 Azure value reference guide

#### Core account details (all configurations)

| Field                 | Value                                          |
| --------------------- | ---------------------------------------------- |
| `tenant_id`           | `<TENANT_ID>`                                  |
| `management_group_id` | `<MG_ID>` (Relevant only when onboarding a MG) |
| `subscription_id`     | `<HOST_SUBSCRIPTION_ID>`                       |

#### ADS details (if ADS is enabled)

Provide the value obtained during Step 3.2:

| Field                           | Value                             |
| ------------------------------- | --------------------------------- |
| `ads_image_gallery_resource_id` | `<ADS_IMAGE_GALLERY_RESOURCE_ID>` |

#### ADS / DSPM details (if ADS or DSPM is enabled)

Provide the values obtained during Phase 3:

| Field                     | Value        |
| ------------------------- | ------------ |
| `resource_group_name`     | `<RG_NAME>`  |
| `resource_group_location` | `<LOCATION>` |

#### Audit Logs details (if Audit Logs is enabled)

Provide the values obtained during Phase 4:

| Field                                      | Value                    |
| ------------------------------------------ | ------------------------ |
| `eventhub_audit_client_id`                 | `<AUDIT_UAMI_CLIENT_ID>` |
| `namespace`                                | `<EH_NAMESPACE>`         |
| `eventhub_name`                            | `<EH_NAME>`              |
| `eventhub_resource_group_name`             | `<RG_NAME>`              |
| `azure_audit_eventhub_consumer_group_name` | `<EH_CONSUMER_GROUP>`    |
| `storage_account_name`                     | `<STORAGE_ACCOUNT_NAME>` |

***

### 5.3 Complete onboarding

In the Azure onboarding wizard in Cortex, click **Save**. The new Azure cloud instance is created and is connected to Azure. You can view the Azure cloud instance status in Data Sources & Integrations. The initial discovery scan is started. When the scan is complete, you can view your cloud assets in Asset Inventory.

***
