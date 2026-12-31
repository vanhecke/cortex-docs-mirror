# Manage an agent installation package
> Manage Cortex XDR agent installation packages and their deployment settings in Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../../install-and-manage-endpoints/manage-an-agent-installation-package.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/create-an-agent-installation-package/manage-an-agent-installation-package, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/create-an-agent-installation-package/manage-an-agent-installation-package

You can manage agent installation packages on the Agent Installations page. To manage a specific package, right-click the agent version, and select the desired action:

[only XSIAM]

* **Edit** the package name or description. You can't change the package's agent type. To use a different agent type, create a new installation package.
*   **Delete the installation package.** Deleting an installation package does not uninstall the Cortex XDR agent software from any endpoints.

[/only]

[only CLOUD-RT]

* **Edit** the package name or description. You can't change the package's agent type.
*   **Delete the installation package.** Deleting an installation package does not uninstall the Cortex XDR agent software from any endpoints.

[/only]

    Since Cortex relies on the installation package ID to approve agent registration during the installation, we recommend that you don't delete the installation package of active endpoints. If you install the Cortex XDR agent from a package after you delete it, Cortex denies the registration request leaving the agent in an unprotected state. Hiding the installation package removes it from the default list of available installation packages, and can be useful for preventing confusion within the management console main view. The hidden installation can be viewed by removing the default filter.

* **Copy text to clipboard** to copy the text from a specific field in the row of an installation package.
* **Hide installation packages.** Using the Hide option provides a quick method to filter out results based on a specific value in the table. You can also use the filters at the top of the page to build a filter from scratch. To create a persistent filter, save ([[icon: save icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/GD6sG6FlxDWxAn13_eZuUQ/91mu4_uQylT4jcevVn7qvg-GD6sG6FlxDWxAn13_eZuUQ)) it.
