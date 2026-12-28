---
description: Manage cloud instances in Cortex Cloud Posture Management.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Manage cloud instances

1. Navigate to Settings → Data Sources & Integrations.
2. Find the cloud instance by clicking the CSP name or using the **Search** field.
3. In the row for the cloud instance, click **View Details**. The **Cloud Instances** page is displayed, filtered by the CSP you selected.
4. In the **Cloud Instances** page, you can filter the results by any heading and value.
5. Click on an instance name to open the details pane for that instance.
6.  You can perform the following actions on each cloud instance:

    <table><thead><tr><th width="267.4478759765625">Action</th><th>Instructions</th></tr></thead><tbody><tr><td>Discover Now</td><td>To initiate a discovery scan, in the row for the cloud instance, right-click and select <strong>Discover Now</strong>. Alternatively, in the details pane, click the more options icon and select <strong>Discover Now</strong>.</td></tr><tr><td>Rescan all failed serverless functions</td><td>To rescan every serverless function on the cloud instance whose last scan failed after all automatic retries, click the instance name to open the details pane, click the more options icon, and select <strong>Rescan all failed serverless functions</strong>. Use this action after you fix the cause of the scanning errors. The rescan runs in the background and can take some time.<br><br>This option appears only when the instance is enabled and <strong>Serverless</strong> scanning is enabled on it. It isn't available to users with a view-only role.</td></tr><tr><td>Enable/Disable</td><td>In the row for the cloud instance, right-click and select <strong>Enable</strong> or <strong>Disable</strong>. Alternatively, in the details pane, click the more options icon and select <strong>Enable</strong> or <strong>Disable</strong>.</td></tr><tr><td>Delete</td><td>In the row for the cloud instance, right-click and select <strong>Delete</strong>. Alternatively, in the details pane, click the more options icon and select <strong>Delete</strong>.</td></tr><tr><td>Create a new instance</td><td>Click <strong>New Instance</strong> and select the type of CSP of which you want to create a new instance. Follow the onboarding wizard to define its settings.</td></tr><tr><td>Edit configuration</td><td><p>In the row for the cloud instance, right-click and select <strong>Configuration</strong>. Alternatively, in the details pane, click the edit button. Follow the onboarding wizard to edit the cloud instance's settings.</p><p>You must execute the updated template in the CSP environment for the configuration changes to be applied.</p></td></tr></tbody></table>

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p><strong>Important:</strong> When you disable a cloud instance, Cortex stops collecting data from all of its accounts (for example, AWS accounts, Azure subscriptions, or GCP projects). Within about 2 hours, Cortex removes the assets of these accounts from the asset inventory, unless another data source, such as the Cortex XDR agent, also reports them. Cortex then deletes the findings linked to the removed assets, and can close the issues linked to those findings. The same applies when you disable an individual account in a cloud instance or delete a cloud instance. Cortex does not keep the history of removed assets. If you enable the cloud instance again, Cortex discovers the assets again on the next discovery scan. To keep the assets and their findings visible, do not disable the cloud instance.</p></div>
