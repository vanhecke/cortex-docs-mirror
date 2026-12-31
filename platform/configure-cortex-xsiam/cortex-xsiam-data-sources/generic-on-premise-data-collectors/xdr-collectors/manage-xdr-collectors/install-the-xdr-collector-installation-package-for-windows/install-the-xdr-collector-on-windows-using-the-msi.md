# Install the XDR collector on Windows using the MSI
> Install an XDR Collector MSI for Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/install-the-xdr-collector-installation-package-for-windows/install-the-xdr-collector-on-windows-using-the-msi, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/install-the-xdr-collector-installation-package-for-windows/install-the-xdr-collector-on-windows-using-the-msi, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/install-the-xdr-collector-installation-package-for-windows/install-the-xdr-collector-on-windows-using-the-msi

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

Use the following workflow to install the XDR Collector using the MSI file.

[only XSIAM XDR]

Before completing this task, ensure that you [create and download a Cortex XDR Collector installation package](../create-an-xdr-collector-installation-package.md) in Cortex.

[/only]

[only CLOUD-RT]

Before completing this task, ensure that you [create and download a Cortex Cloud Collector installation package](../../../../../../configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/create-an-xdr-collector-installation-package.md) in Cortex Cloud.

[/only]

To install an XDR Collector installation package on Windows using the MSI file.

**Note:**
When the package is executed using the MSI, an installation log is generated in `%TEMP%\MSI<Random characters>.log` by default.

[only XSIAM XDR]

1. With Administrator level privileges, run the MSI file that you downloaded in Cortex on the collector machine. The installer displays a welcome dialog.
2. Click Next.
3. Select I accept the terms in the License Agreement and click Next.
4. Install the XDR Collector. The installer displays the User Account Control dialog box.
5. Click Yes.
6. After you complete the installation, verify that the Cortex XDR Collector can establish a connection with Cortex.

[/only]

[only CLOUD-RT]

1. With Administrator level privileges, run the MSI file that you downloaded in Cortex Cloud on the collector machine. The installer displays a welcome dialog.
2. Click Next.
3. Select I accept the terms in the License Agreement and click Next.
4. Install the XDR Collector. The installer displays the User Account Control dialog box.
5. Click Yes.
6. After you complete the installation, verify that the Cortex Cloud Collector can establish a connection with Cortex Cloud.

[/only]

**Note:**
If the XDR Collector does not connect to Cortex, verify your internet connection on the collector machine. If the XDR Collector still does not connect, verify that the installation package has not been removed from the Cortex tenant.
