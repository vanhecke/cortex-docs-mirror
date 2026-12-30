# View and manage outposts

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > View and manage outposts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/view-and-manage-outposts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/view-and-manage-outposts
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/view-and-manage-outposts
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn how to view outposts, check their status and version, and manage them from the All Outposts page.

After you create and deploy an outpost, you monitor and manage it from the **All Outposts** page. This page lists every outpost in your Cortex Cloud tenant, across all cloud service providers (CSPs), and shows the status and version of each outpost.

To open the page, navigate to **Settings → Data Sources & Integrations → Outposts**.

## Outpost status

The **Status** column shows the overall health of each outpost. An icon next to the status helps you identify outposts that need attention.

| Status | Icon | Description |
| --- | --- | --- |
| Connected | Green check mark | The outpost is connected to Cortex Cloud. |
| Warning | Yellow alert | The outpost has issues that you should review. |
| Error | Red X | The outpost has errors that you need to resolve. |
| Disabled | Gray minus sign | The outpost is disabled. |

A newly deployed outpost appears in **Connected** status after the outpost template deployment completes. For details, see [Outpost creation workflow](outpost-creation-workflow.md).

To investigate an outpost that is not connected, right-click the outpost and select **View Outpost errors**.

## Outpost updates

An **Update available** indicator appears next to the outpost status, for any status value, when an outpost needs to be updated. The updated template is older than the current template.

Hover over the **Update available** indicator to see the version details.

The indicator does not appear when the outpost template is current, or before the outpost reports its version to Cortex Cloud.

To update the outpost, right-click the outpost and select **Edit** to download the updated template, and then run the template again in your CSP account. For AWS outposts that you deployed with CloudFormation, create a new stack with the updated template rather than updating the existing stack.

## Outpost management

Right-click an outpost in the table to manage it. The available actions depend on the outpost type, its status, and your user role.

* **Edit:** Change the outpost configuration. Not available for Cortex-managed outposts. The account identifier (the AWS **Account ID**, the GCP **Project ID**, or the Azure **Tenant ID**) is shown but cannot be changed.
  * If you change only the instance name, Cortex Cloud applies the change immediately without generating a new template, and shows **Your changes have been applied successfully.**
  * If you change other settings, such as the regions in **Modify Scope by Regions** or the cloud tags, download the updated template and deploy it again in your CSP account.
  * For AWS outposts, you can only download a template for the same IaC tool that you chose when you created the outpost. For an outpost created with CloudFormation, either with **Execute in AWS** or **Download CloudFormation**, click **Download CloudFormation**, and deploy the updated template as a new stack rather than updating the existing stack. For an outpost created with Terraform, click **Download Terraform**.
  * For custom outposts, you can edit all the settings in the **Custom Outpost** wizard. The same rules apply for the instance name and for deploying the updated template.
* **Delete:** Delete the outpost. For details, see [Delete an outpost](#delete-an-outpost).
* **View Outpost Instances:** View the cloud instances that use the outpost. Available only when at least one cloud instance uses the outpost.
* **View Outpost errors:** View the open errors and issues for the outpost. Not available when the outpost status is `Connected`.

> **Note:** Users with a view-only role can view outposts but cannot edit or delete them.

> **Note:** If you edit an outpost whose previous changes are still pending, because the template from the earlier edit has not yet been deployed in your CSP, Cortex Cloud first shows **Previous edits pending your action in the CSP**. Click **Show how to apply these changes** to see the deployment options for the pending template. Under **Manage unsaved changes**, select one of the following options:
>
> **Note:** * **Revoke pending changes:** Discard the pending changes, and then click **Revoke**.
> * **Edit pending state:** Continue editing on top of the pending changes, and then click **Edit**.
>
> **Note:** If you already deployed a template from the previous edit in your CSP, those changes are applied.

To create a new outpost, click **New Outpost** and select the CSP. For details, see [Outpost creation workflow](outpost-creation-workflow.md).

### Delete an outpost

Before you delete an outpost, move all cloud instances that use it to a different outpost. If any cloud instances still use the outpost, Cortex Cloud lists them and asks you to confirm before you continue.

After Cortex Cloud deletes the outpost, clean up the outpost permissions and resources in your CSP account.
