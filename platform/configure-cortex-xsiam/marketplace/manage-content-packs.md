# Manage content packs
> Install, update, revert, and delete Cortex Marketplace content packs.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/marketplace/manage-content-packs, cortex-xdr/configure-cortex-xdr/marketplace/manage-content-packs, cortex-cloud-posture-management/marketplace/manage-content-packs, cortex-cloud-runtime-security/marketplace/manage-content-packs, cortex-agentix/configure-cortex-agentix/marketplace/manage-content-packs

[only XSIAM XDR CLOUD-PM CLOUD-RT]

You can install, delete, update, and revert content packs. Before you install a content pack, you should review the content pack to see what it includes and the various dependencies. The following is the information you can view:

[/only]

[only AGENTIX]

Manage Cortex Marketplace content packs in Cortex AgentiX. Install, update, revert, or delete content packs. Before installation, review each content pack’s included integrations, scripts, playbooks, and dependencies.

For each Marketplace content pack, you can view:

[/only]

* **Details:** General information about the content pack such as installation, content, version, author, and status.
* **Content:** The content to be installed, such as scripts or integrations.
* **Dependencies:** Details of any required content packs and optional content packs that may need to be installed with your content pack.
* **Version History:** View the currently installed version, earlier versions, available updates, and revert if required.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Dependencies**

In Cortex content packs, some objects are dependent on other objects. For example, an issue may be dependent on a playbook, an issue type, and an issue field. A script may be dependent on another script, or an integration. When you place a content pack in your cart, mandatory dependencies including required content packs are added automatically to ensure that the content pack installs correctly.

Optional content packs are used by the content pack you want to install, but are not necessary for installation. When you place a content pack in your cart, you can choose which optional content pack to install. When you install optional content packs, mandatory dependencies in the optional content pack are automatically included.

[/only]

[only AGENTIX]

### Content pack dependencies

In Cortex AgentiX content packs, some objects depend on other objects. For example, an issue may depend on a playbook, issue type, and issue field. A script may depend on another script or integration. When you add a content pack to your cart, required content packs and mandatory dependencies are added automatically. This ensures the content pack installs correctly.

Optional content packs support the content pack you want to install. They are not required for installation. When you add a content pack to your cart, select any optional content packs you need. Required dependencies for selected optional content packs are included automatically.

[/only]

**Note:**
Optional content packs that are already installed are treated like they are required content packs to preserve content integrity.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Install a content pack**

You can only install one content pack at a time. Cortex automatically adds any content that is required to install the content pack. You can also add any optional content packs that use the content pack you want to install.

[/only]

[only AGENTIX]

**Install a Cortex Marketplace content pack**

You can install one Cortex Marketplace content pack at a time. Cortex AgentiX automatically adds required content and dependencies. You can also add optional content packs used by the selected content pack.

[/only]

If you receive an error message when you try to install a content pack, you need to fix the error before installing. If a warning message is issued, you can still download the content pack, but you should fix the problem; otherwise, the content may not work correctly.

**Note:**
Cortex includes a built-in default mail sender. You also have the option of installing a different mail sender content pack, such as [Microsoft Exchange Online](https://cortex.marketplace.pan.dev/marketplace/details/MicrosoftExchangeOnline/).

1. Go to Settings → **Configurations** → **Marketplace** → **Browse** and locate the content pack you want to install.
2. Click the required content pack and review the contents.
3. Click **Install** to add the content pack to the **Cart**.
4.  (Optional) If the content pack includes optional content, select the content packs you want to add.

    The **Cart** displays the number of items you are installing, including any required content packs. You can log in and out, but the content packs remain in the **Cart** until you click either **Empty cart** or **Install**.
5. Click **Install**.
6. After installation, click **Refresh content**.

**Note:**
In addition to content packs that you install from Marketplace, related content packs are automatically downloaded when you adopt playbooks or edit tasks that require content items such as scripts or integrations.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Update a content pack**

Content packs are updated for bug fixes, enhancements, and more. Marketplace is updated every 2 hours and when there is an update available for a content pack, you will see a notification in the **Installed Content Packs** tab in Marketplace.

[/only]

[only AGENTIX]

**Update a Cortex Marketplace content pack**

Content pack updates deliver bug fixes and enhancements. Cortex Marketplace refreshes every two hours. When an update is available, a notification appears in the **Installed Content Packs** tab.

[/only]

In the **Version History** tab of a content pack, you can see the currently installed version, earlier versions, and available updates. You can revert to a previous version of a content pack if required.

All dependent content packs update automatically with the content pack.

**Note:**
### Tip

You can also find content packs that require updates by going to **Settings** → **Data Sources & Integrations** and filtering by **Pack Version** = **Update Available**. If you click on an integration in the filtered list, there is a link to the content pack in Marketplace for updates.

**Note:**
Third-party product integrations are developed and tested against a specific product version. For products that are on-prem or cloud-based with specific API versions, the version developed and tested against will be included in the integration's documentation. Newer versions of the product are not always immediately tested, and it is expected that products maintain API compatibility upon release of newer product versions. When upgrading to a newer product version, it is highly recommended to test the integration in a dev environment before deploying to production.

**Warning:**
### Caution

If you want to downgrade, any content that depends on the content pack including any customizations may be deleted if it does not exist in the target content pack version.

1. In the **Show** field of the **Installed Content Packs** tab, select **Update available** to display the content packs that are available to update.
2. Click the content pack you want to update.
3. In the **Version History** tab of the content pack, view the available updates.
4.  Click **Update**. If there is more than one update available, click the version to update.

    If you choose to install the latest version it includes the previous version. If you have made any customizations these are included in any update. If any dependencies require updating, these are automatically added.
5. Click **Install**.
6. After the content pack installs, click **Refresh content**.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Revert a content pack**

You can revert to an earlier version of an installed content pack. Items that are not included in the version are also deleted, such as detached playbooks or scripts that use other scripts from the content pack. This may cause other content packs to stop working

[/only]

[only AGENTIX]

**Revert a content pack to an earlier version**

You can revert an installed content pack to an earlier version. Items missing from the target version are also deleted. These items can include detached playbooks or scripts that use content pack scripts. This may cause other content packs to stop working.

[/only]

1. In the **Installed Content Packs** tab, click the content pack you want to revert.
2. In the **Version History** tab, select the version to which you want to revert.
3. Click **Revert to this version**. The version will be added to your **Cart**.
4. In the **Cart**, click **Downgrade**.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Delete a content pack**

When you delete a content pack, all content is deleted, including all detached and customized content.

[/only]

[only AGENTIX]

**Delete a Cortex Marketplace content pack**

When you delete a Cortex Marketplace content pack, all associated content is deleted. This includes detached and customized content.

[/only]

**Warning:**
### Caution

If another content pack is dependent on the content pack you want to delete, it may break the other content pack. You can reinstall the content pack, but you cannot restore detached and customized content.

1. Go to Settings → **Configurations** → **Marketplace** → **Installed Content Packs**.
2. In the **Content Packs Library** section, search for the content pack and select the content pack you want to delete.
3. Click the trash can icon.
4. Review the warning message and click **Delete**.
