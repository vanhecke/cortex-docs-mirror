# Manually connect a cloud instance
> Manually connect a cloud instance to Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/manually-connect-a-cloud-instance, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/manually-connect-a-cloud-instance, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/manually-connect-a-cloud-instance, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/manually-connect-a-cloud-instance, data-security-documentation/onboard-and-configure/csp-onboarding/manually-connect-a-cloud-instance-fix-tables

When onboarding your cloud instance using the onboarding wizard, after you download the authentication template and execute it in your cloud environment, notification is sent to Cortex and a cloud instance is created. This connection between your cloud environment and the Cortex cloud instance typically occurs automatically.

There are several scenarios when the instance should be connected manually:

* You executed the template in your cloud environment and your environment is an air-gapped network. In this case, the notification to create the instance in Cortex does not happen.
* You have executed the template, but the instance has not appeared in **Cloud Instances**. This is often due to connectivity or firewall issues.
* You have a specific need to connect the instance manually.

To manually connect a cloud instance, you need to identify the pending instance you want to connect. In **Cloud Instances**, remove the default filter that excludes pending instances. Right-click on a pending instance and select **View Details** to see the configuration details of that specific pending instance. After you have identified the pending instance you want to connect manually, right-click and select **Manually connect an instance**. For more information on pending instances, see [Pending cloud instances](pending-cloud-instances.md).

[only XSIAM XDR CLOUD-PM CLOUD-RT]

For IBM Cloud, you must always connect the instance manually. See Manually connect the cloud instance.

[/only]

**AWS**
In AWS Management Console, navigate to [CloudFormation](https://console.aws.amazon.com/cloudformation/). Use the following table to guide you on where to obtain the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

| Connect Instance input field | Value |
|---|---|
| Organization ID | Onboarded organization ID. |
| Organizational Unit ID | Onboarded organizational unit ID. |
| Account ID | Onboarded account ID. |
| Role ARN | The value of **Outputs → CORTEXXDRARN**. |
| External ID | The value of **Parameters → ExternalID**. |
| Audit Logs SQS URL | The value of **Resources → CloudTrailLogsQueue**. |
| Audit Logs Role ARN | The value of **Resources → CloudTrailReadRole → ARN**. |
| Audit Logs Audience | Automatically populated. |
| Outpost Scanner Role ARN | The value of **Resources → CortexPlatformScannerRole → ARN.** |

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**GCP**
1. Open your local terminal (Command prompt, PowerShell, or Terminal).
2.  Log in to your GCP account using the gcloud CLI:

    ```
    gcloud auth login
    ```
3.  Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

[/only]

[only DSPM]

**GCP**
* Open your local terminal (Command prompt, PowerShell, or Terminal).
*   Log in to your GCP account using the gcloud CLI:

    ```
    gcloud auth login
    ```
*   Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

[/only]

    ```
    terraform output -json
    ```

Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

| Connect Instance input field | Value |
|---|---|
| Organization ID | organization\_id.value |
| Project ID | project\_id.value |
| Folder ID | folder\_id.value |
| Service Account Email | service\_account\_email.value |
| Audit Logs Audit Pubsub Subscription ID | resources\_data.value.AUDIT\_LOGS.audit\_pubsub\_subscription\_id |
| Audit Logs Service Account Email | resources\_data.value.AUDIT\_LOGS.audit\_service\_account\_email |
| Outpost Scanner Service Account Email | resources\_data.value.OUTPOST\_SCANNER.outpost\_scanner\_service\_account\_email |

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Azure with Terraform**
1. Open your local terminal (Command prompt, PowerShell, or Terminal).
2.  Log in to your Azure account using the Azure CLI:

    ```
    az login
    ```
3.  Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

[/only]

[only DSPM]

**Azure with Terraform**
* Open your local terminal (Command prompt, PowerShell, or Terminal).
*   Log in to your Azure account using the Azure CLI:

    ```
    az login
    ```
*   Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

[/only]

    ```
    terraform output -json
    ```

Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

| Connect Instance input field | Value |
|---|---|
| Resource Group Location (only for subscription scope) | Onboarded resource group location |
| Resource Group Name | Automatically populated |
| Audit Logs Audience | Automatically populated |
| Audit Logs Storage Account Name | resources\_data.value.AUDIT\_LOGS.storage\_account\_name |
| Audit Logs Tenant ID | Automatically populated |
| Audit Logs Client ID | resources\_data.value.AUDIT\_LOGS.client\_id |
| Audit Logs Namespace | resources\_data.value.AUDIT\_LOGS.namespace |
| Audit Logs Eventhub Name | resources\_data.value.AUDIT\_LOGS.eventhub\_name |
| Audit Logs Azure Audit Eventhub Consumer Group Name | resources\_data.value.AUDIT\_LOGS.azure\_audit\_eventhub\_consumer\_group\_name |
| Service Principal Object Id | Automatically populated when Cortex finds the Cortex service principal in your tenant. Otherwise, run `az ad sp show --id <client-id> --query id -o tsv`, where `<client-id>` is the **Client Id** value in the **Connect Instance** dialog. |
| Policy Assignment Id (management group and tenant scope) | The `policy_assignment_id` value under `resources_data` in the output. Appears only when Cortex deploys the Azure policy. |

**Azure Portal**
Use this tab for ARM deployments and for any Azure deployment where you look up the values in the Azure portal. Navigate to the [Microsoft Azure Portal](http://portal.azure.com/) and log in.

Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

| Connect Instance input field | Value |
|---|---|
| Resource Group Location (only for subscription scope) | Onboarded resource group location |
| Resource Group Name | Automatically populated |
| Audit Logs Audience | Automatically populated |
| Audit Logs Storage Account Name | Navigate to **Storage accounts** and filter by resource group. |
| Audit Logs Tenant ID | Automatically populated |
| Audit Logs Client ID | Navigate to **App registrations** and sort by time. The default name starts with "auditlogsapp". |
| Audit Logs Namespace | Navigate to **Event Hubs** and filter by resource group. |
| Audit Logs Eventhub Name | Navigate to **Event Hubs** and select the Event Hub Namespace. Under **Event Hubs**, take the value in the **Name** column. |
| Audit Logs Azure Audit Eventhub Consumer Group Name | Navigate to **Event Hubs** and select the Event Hub Namespace and then the Event Hub. Under **Consumer Groups**, use the value in the **Name** column, but not ‘$Default’. |
| Service Principal Object Id | Automatically populated when Cortex finds the Cortex service principal in your tenant. Otherwise, find the enterprise application whose application ID matches the **Client Id** value in the **Connect Instance** dialog, and copy its object ID. |
| Policy Assignment Id (management group and tenant scope) | In Azure Policy, find the Cortex policy assignment at the onboarded management group scope (for tenant scope, the tenant root management group), and copy its assignment ID. The assignment ID has the format `/providers/Microsoft.Management/managementGroups/<MG_ID>/providers/Microsoft.Authorization/policyAssignments/<name>`. Appears only when Cortex deploys the Azure policy. |

**OCI**
1. Open your local terminal (Command prompt, PowerShell, or Terminal).
2.  Log in to your OCI account using the OCI CLI:

    ```
    oci session authenticate
    ```
3.  Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

    ```
    terraform output -json
    ```
4.  Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

[/only]

[only DSPM]

| Connect Instance input field | Value |
|---|---|
| **Resource Group Location** (only for subscription scope) | Onboarded resource group location |
| **Resource Group Name** | Automatically populated |
| **Audit Logs Audience** | Automatically populated |
| **Audit Logs Storage Account Name** | Navigate to **Storage accounts** and filter by resource group. |
| **Audit Logs Tenant ID** | Automatically populated |
| **Audit Logs Client ID** | Navigate to **App registrations** and sort by time. The default name starts with "auditlogsapp". |
| **Audit Logs Namespace** | Navigate to **Event Hubs** and filter by resource group. |
| **Audit Logs Eventhub Name** | Navigate to **Event Hubs** and select the Event Hub Namespace. Under **Event Hubs**, take the value in the **Name** column. |
| **Audit Logs Azure Audit Eventhub Consumer Group Name** | Navigate to **Event Hubs** -and select the Event Hub Namespace and then the Event Hub. Under **Consumer Groups**, use the value in the **Name** column, but not ‘$Default’. |
| **Service Principal Object Id** | Automatically populated when Cortex Data Security finds the Cortex service principal in your tenant. Otherwise, find the enterprise application whose application ID matches the **Client Id** value in the **Connect Instance** dialog, and copy its object ID. |
| **Policy Assignment Id** (management group and tenant scope) | In Azure Policy, find the Cortex policy assignment at the onboarded management group scope (for tenant scope, the tenant root management group), and copy its assignment ID. The assignment ID has the format `/providers/Microsoft.Management/managementGroups/<MG_ID>/providers/Microsoft.Authorization/policyAssignments/<name>`. Appears only when Cortex Data Security deploys the Azure policy. |

**OCI**
* Open your local terminal (Command prompt, PowerShell, or Terminal).
*   Log in to your OCI account using the OCI CLI:

    ```
    oci session authenticate
    ```
*   Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

    ```
    terraform output -json
    ```
* Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

[/only]

| Connect instance input field | Value |
|---|---|
| Tenancy OCID | tenancy\_ocid.value |
| Home Region | home\_region.value |
| Cortex Policy | cortex\_policy.value |
| Cortex Group | cortex\_group.value |
| Authentication Method | The authentication method being used |

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Alibaba Cloud**
1. Open your local terminal (Command prompt, PowerShell, or Terminal).
2.  Log in to your Alibaba Cloud account using the aliyun CLI:

    ```
    aliyun auth login
    ```
3.  Display the values of all defined output variables in your Terraform configuration, formatted as a JSON object:

    ```
    terraform output -json
    ```
4.  Use the following table to guide you on which values in the output map to the necessary input for the manual onboarding. Not every field appears in every manual onboarding instance.

| Connect instance input field | Value |
|---|---|
| Alibaba Cloud Account ID | alibaba\_cloud\_account\_id.value |
| Alibaba Cloud Region | alibaba\_cloud\_region.value |
| RAM Role ARN | ram\_role\_arn.value |
| OIDC Provider ARN | oidc\_provider\_arn.value |
| authentication method | The authentication method being used |

[/only]
