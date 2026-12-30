# Manage cloud instances

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Administration and troubleshooting > Manage instances > Manage cloud instances
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/manage-cloud-instances
Products: cortex-cloud, cortex-cloud-runtime
1. Navigate to Settings → Data Sources & Integrations.
2. Find the cloud instance by clicking the CSP name or using the **Search** field.
3. In the row for the cloud instance, click **View Details**. The **Cloud Instances** page is displayed, filtered by the CSP you selected.
4. In the **Cloud Instances** page, you can filter the results by any heading and value.
5. Click on an instance name to open the details pane for that instance.
6.  You can perform the following actions on each cloud instance:

| Action | Instructions |
| --- | --- |
| Discover Now | To initiate a discovery scan, in the row for the cloud instance, right-click and select **Discover Now**. Alternatively, in the details pane, click the more options icon and select **Discover Now**. |
| Rescan all failed serverless functions | To rescan every serverless function on the cloud instance whose last scan failed after all automatic retries, click the instance name to open the details pane, click the more options icon, and select **Rescan all failed serverless functions**. Use this action after you fix the cause of the scanning errors. The rescan runs in the background and can take some time. This option appears only when the instance is enabled and **Serverless** scanning is enabled on it. It isn't available to users with a view-only role. |
| Enable/Disable | In the row for the cloud instance, right-click and select **Enable** or **Disable**. Alternatively, in the details pane, click the more options icon and select **Enable** or **Disable**. |
| Delete | In the row for the cloud instance, right-click and select **Delete**. Alternatively, in the details pane, click the more options icon and select **Delete**. |
| Create a new instance | Click **New Instance** and select the type of CSP of which you want to create a new instance. Follow the onboarding wizard to define its settings. |
| Edit configuration | In the row for the cloud instance, right-click and select **Configuration**. Alternatively, in the details pane, click the edit button. Follow the onboarding wizard to edit the cloud instance's settings. You must execute the updated template in the CSP environment for the configuration changes to be applied. |

    > **Warning:**
> **Important:** When you disable a cloud instance, Cortex stops collecting data from all of its accounts (for example, AWS accounts, Azure subscriptions, or GCP projects). Within about 2 hours, Cortex removes the assets of these accounts from the asset inventory, unless another data source, such as the Cortex XDR agent, also reports them. Cortex then deletes the findings linked to the removed assets, and can close the issues linked to those findings. The same applies when you disable an individual account in a cloud instance or delete a cloud instance. Cortex does not keep the history of removed assets. If you enable the cloud instance again, Cortex discovers the assets again on the next discovery scan. To keep the assets and their findings visible, do not disable the cloud instance.

### Monitor cloud integration instance health

Monitoring cloud integration instance health ensures continuous, reliable operation, facilitating issue response and improving overall security posture.

1. Navigate to Settings → Data Sources & Integrations.
2.  In the relevant cloud integration instance row, click the View Details link and then click a specific Instance Name.

    From the list of health statuses, you can click the following to see automation instance health status:

    * Permissions: Shows any permission issues or missing permissions for the instance.
    *   Automation: Indicates any errors during automation instance creation or configuration.

        Currently, automation permission errors or missing automation permissions do not affect the Automation health status. You can view any permission errors or missing permissions in the Permissions health status.
