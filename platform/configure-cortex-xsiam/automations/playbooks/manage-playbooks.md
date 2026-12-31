# Manage playbooks
> Create, organize, enable, and maintain Cortex playbooks.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/manage-playbooks, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/manage-playbooks, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/manage-playbooks, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/manage-playbooks, cortex-agentix/configure-cortex-agentix/automations/playbooks/manage-playbooks

[only XSIAM]

The **Playbooks** page is organized to help you easily access and utilize playbooks specific to your use cases. It contains two main sections: key playbook details at the top and a table listing all the playbooks in your Org repository at the bottom.

### Monitor Cortex XSIAM playbook status

Playbook statuses track the progress of automation tasks and identify any issues or delays. If needed, you can then take corrective actions to ensure smooth workflow execution and operational efficiency. The status includes how many playbooks:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

The **Playbooks** page is organized to help easily access and utilize playbooks specific to your use cases. It contains two main sections, key playbook details on the top and a table listing all the playbooks in your Org repository on the bottom.

[/only]

[only AGENTIX]

The **Playbooks** page helps you access playbooks for your use cases. It shows summary details at the top and your Org repository table below.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Playbook status**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Playbook statuses enable tracking the progress of automation tasks and identifying any issues or delays. If needed, you can then take corrective actions to ensure smooth workflow execution and operational efficiency. The status includes how many playbooks:

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Are in your Org repository
* Are enabled
* Are active
* Are using an automation rule
* Are used as sub-playbooks
* Ran in the past week

[/only]

[only XSIAM]

### Manage playbooks in the Cortex XSIAM Org repository

The playbooks listed in the Org repository table have been either adopted by or built by your organization. The table shows high-level details about the playbooks, including:

[/only]

[only AGENTIX]

Playbook statuses help you track automation progress and identify delays. The status shows how many playbooks:

* Are in your Org repository
* Are enabled
* Are active
* Use an automation rule
* Are used as sub-playbooks
* Ran during the last week

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**The Org repository table**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

The playbooks listed in the Org repository table have been either adopted by or built by your organization. The table shows high level details about the playbooks, including:

[/only]

[only XSIAM XDR]

* Playbook name
* Description
* Status
* Source
* Whether the playbook is Autonomous
* Enabled and disabled automation rules associated with the playbook
* How many playbooks it serves as a sub-playbook in
* Last updated
* Updated by
* The content pack the playbook is a part of
* Playbook tags

[/only]

[only CLOUD-PM CLOUD-RT]

* Playbook name
* Description
* Status
* Source
* Enabled and disabled automation rules associated with the playbook
* How many playbooks it serves as a sub-playbook in
* Last updated
* Updated by
* The content pack the playbook is a part of
* Playbook tags

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

When you right-click a specific playbook, you can choose to open it in the editor, duplicate, disable, download, or remove it.

[/only]

[only XSIAM]

Playbooks in your **Org Playbooks** can be triggered to run by automation rules, jobs, or can be manually run on one or more issues.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Playbooks in your **Org Playbooks** can be triggered to run by automation rules or can be manually run on one or more issues.

[/only]

[only AGENTIX]

The Org repository table lists playbooks your organization adopted or built. It shows:

* Playbook name, description, status, source, and tags
* Associated enabled and disabled automation rules
* Sub-playbook use, last update details, and content pack

Right-click a playbook to open it in the editor, duplicate it, disable it, download it, or remove it.

Playbooks in **Org Playbooks** can run through automation rules, jobs, or manual issue runs.

[/only]

Every playbook you adopt from the Playbook Catalog is bundled inside a Marketplace content pack.

* **When you adopt a playbook:** The system automatically downloads the parent content pack and displays it under **Marketplace** → **Installed Content Packs**.
* **When you remove a playbook:** Removing a playbook from **Org Playbooks** immediately prevents it from being triggered manually or by new automation rules. The parent content pack, including its scripts and integrations, remains installed so that other dependent playbooks do not break.

To remove the content pack completely, uninstall it manually from **Marketplace** after you verify that no active automation rules reference it.

[only XSIAM]

### Find and adopt Cortex XSIAM playbooks from the Playbook Catalog

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Playbook Catalog**

[/only]

The **Playbook Catalog** contains all the playbooks available in Marketplace, organized by cards.

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

You can search for specific playbooks in the **Search by** filter according to the following criteria:

[/only]

[only XSIAM]

* **Everywhere (default)**: Searches for the specified keyword across all fields, including the playbook name, description, and tags.
* **Name**: Limits the search to the playbook title.
* **Description**: Searches within the playbook's detailed description for matching terms.
* **Tag**: Filters playbooks by specific metadata tags assigned to them.
* **Content pack**: Filters the catalog to show only playbooks that belong to a specific content pack.

[/only]

[only XDR]

You can search for specific playbooks in the **Search by** filter according to the following search criteria:

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

* **Everywhere (default)**: Searches for the specified keyword across all fields, including the playbook name, description, and tags.
* **Name**: Limits the search to the title of the playbook.
* **Description**: Searches within the playbook's detailed description for matching terms.
* **Tag**: Filters playbooks by specific metadata tags assigned to them.
* **Content pack**: Filters the catalog to show only playbooks that belong to a specific content pack.

[/only]

Clicking a playbook card provides a preview of the playbook. If it is relevant for your use case, click **Adopt this playbook** to bring it into your Org repository and make it available to run.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Note:**
* The library by default shows only playbooks that are not adopted. Click the **Show Adopted** checkbox to show the adopted playbooks, indicated by an **Adopted** mark.
* The library shows the most updated playbook version. Adopting an older version than shown should be done through Marketplace.
* Adopting a playbook does not make it run. Some content packs include recommended automation rules. When you configure automation rules, you can view the recommendations. See [Create an automation rule](../create-an-automation-rule.md).

[/only]

[only AGENTIX]

**Note:**
* The library initially shows only unadopted playbooks. Select **Show Adopted** to include adopted playbooks.
* The library displays the latest version. Adopt an older version through Marketplace.
* Adopting a playbook does not run it. Content packs can include recommended automation rules. See [Create an automation rule](../create-an-automation-rule.md).

[/only]
