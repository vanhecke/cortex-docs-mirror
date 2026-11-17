---
description: Manage cloud instances connected to Cortex XSIAM.
tags:
  - cortex-xsiam
  - automations-and-soar
---

# Manage cloud instances

1. Navigate to Settings → Data Sources & Integrations.
2. Find the cloud instance by clicking the CSP name or using the **Search** field.
3. In the row for the cloud instance, click **View Details**. The **Cloud Instances** page is displayed, filtered by the CSP you selected.
4. In the **Cloud Instances** page, you can filter the results by any heading and value.
5. Click on an instance name to open the details pane for that instance.
6.  You can perform the following actions on each cloud instance:

    | Action                | Instructions                                                                                                                                                                                                                                                                                                                                    |
    | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Discover Now          | To initiate a discovery scan, in the row for the cloud instance, right-click and select **Discover Now**. Alternatively, in the details pane, click the more options icon and select **Discover Now**.                                                                                                                                          |
    | Enable/Disable        | In the row for the cloud instance, right-click and select **Enable** or **Disable**. Alternatively, in the details pane, click the more options icon and select **Enable** or **Disable**.                                                                                                                                                      |
    | Delete                | In the row for the cloud instance, right-click and select **Delete**. Alternatively, in the details pane, click the more options icon and select **Delete**.                                                                                                                                                                                    |
    | Create a new instance | Click **New Instance** and select the type of CSP of which you want to create a new instance. Follow the onboarding wizard to define its settings.                                                                                                                                                                                              |
    | Edit configuration    | <p>In the row for the cloud instance, right-click and select <strong>Configuration</strong>. Alternatively, in the details pane, click the edit button. Follow the onboarding wizard to edit the cloud instance's settings.</p><p>You must execute the updated template in the CSP environment for the configuration changes to be applied.</p> |

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p><strong>Important:</strong> When you disable a cloud instance, Cortex stops collecting data from all of its accounts (for example, AWS accounts, Azure subscriptions, or GCP projects). Within about 2 hours, Cortex removes the assets of these accounts from the asset inventory, unless another data source, such as the Cortex XDR agent, also reports them. Cortex then deletes the findings linked to the removed assets, and can close the issues linked to those findings. The same applies when you disable an individual account in a cloud instance or delete a cloud instance. Cortex does not keep the history of removed assets. If you enable the cloud instance again, Cortex discovers the assets again on the next discovery scan. To keep the assets and their findings visible, do not disable the cloud instance.</p></div>
