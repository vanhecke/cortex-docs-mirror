# Create an XDR Collector installation package
> Configure on-premises data collection for Cortex.
Applies to: XDR CLOUD-RT
Other versions: XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/create-an-xdr-collector-installation-package.md`
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/create-an-xdr-collector-installation-package, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/create-an-xdr-collector-installation-package

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

To install a Cortex XDR Collector for the first time, you must first create an XDR Collector installation package. After you create and download an installation package, you can then install it directly on the collector machine or you can use a software deployment tool of your choice to distribute the software to multiple collector machines.

To install the XDR Collector software, you must use a valid installation package that exists in your XDR Collectors console. If you delete an installation package, any XDR Collectors installed from this package are not able to register to Cortex .

**Note:**
XDR Collectors cannot be moved between Cortex managing servers. In this situation, you need to uninstall the existing collector, and then install a new collector using an installation package from the new managing server. For more information on uninstalling, see [Uninstall the XDR Collector](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/uninstall-the-xdr-collector.md).

To create a new installation package.

1.  In Cortex, select Settings [icon: 403822 spr] → Configurations → XDR Collectors → Installers.

[only XDR]

2.  Click Create.

3.  Enter a unique Name and an optional Description to identify the installation package.

[/only]

[only CLOUD-RT]

    [icon: xdr collectors installations]
2.  Click Create.

    [icon: create new installer]
3.  Enter a unique Name and an optional Description to identify the installation package.

[/only]

    The package Name must be no more than 100 characters and can contain letters, numbers, hyphens, underscores, commas, and spaces.
4. Select the Platform for which you want to create the installation package as either Windows or Linux.
5. Select the Version.
6.  Create the installation package.

    Cortex prepares your installation package and makes it available in the XDR Collectors Installations page.
7.  Download your installation package.

    When the status of the package displays `Completed`, right-click the Collector Version row, and click Download.

    * For a Windows installation, select Download 64 bit installer.
    * For a Linux installation, you can Download Linux RPM installer or Download Linux DEB installer (according to your Linux collector machine distribution), and deploy the installers on the on-premise collector machines using the Linux package manager. Alternatively, you can Download Linux SH installer and deploy it manually on the Linux collector machine.

    Once the applicable installation package is downloaded, you can install the package.

    * [Install the XDR Collector installation package for Windows](install-the-xdr-collector-installation-package-for-windows.md).
    * [Install the XDR Collector installation package for Linux](install-the-xdr-collector-installation-package-for-linux.md).
8.  Other available options.

    As needed, you can return to the XDR Collectors Installations page to manage your XDR Collectors installation packages. To manage a specific package, right click the Collector Version, and select the desired action:

    * Edit the package name or description.
    *   Delete the installation package. Deleting an installation package does not uninstall the XDR Collector software from any on-premise collector machines.

[only XDR]

        Since Cortex XDR relies on the installation package ID to approve XDR Collector registration during install, it is not recommended to delete the installation package for any active on-premise collector machines. Hiding the installation package will remove it from the default list of available installation packages, and can be useful to eliminate confusion in the XDR Collectors console main view. These hidden installation can be viewed by removing the default filter.
    * Copy text to clipboard to copy the text from a specific field in the row of an installation package.
    * Hide installation packages. Using the Hide option provides a quick method to filter out results based on a specific value in the table. You can also use the filters at the top of the page to build a filter from scratch. To create a persistent filter, save ([icon: save icon]) it.

[/only]

[only CLOUD-RT]

        Since Cortex Cloud relies on the installation package ID to approve XDR Collector registration during install, it is not recommended to delete the installation package for any active on-premise collector machines. Hiding the installation package will remove it from the default list of available installation packages, and can be useful to eliminate confusion in the XDR Collectors console main view. These hidden installation can be viewed by removing the default filter.
    * Copy text to clipboard to copy the text from a specific field in the row of an installation package.
    * Hide installation packages. Using the Hide option provides a quick method to filter out results based on a specific value in the table. You can also use the filters at the top of the page to build a filter from scratch. To create a persistent filter, save ([icon: save icon] it.

[/only]
