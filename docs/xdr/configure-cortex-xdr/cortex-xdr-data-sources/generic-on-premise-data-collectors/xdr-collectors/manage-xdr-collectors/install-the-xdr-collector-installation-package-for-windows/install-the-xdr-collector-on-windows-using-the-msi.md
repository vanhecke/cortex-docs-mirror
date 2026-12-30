# Install the XDR collector on Windows using the MSI

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Generic on-premise data collectors > XDR Collectors > Manage XDR Collectors > Install the XDR Collector installation package for Windows > Install the XDR collector on Windows using the MSI
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/install-the-xdr-collector-installation-package-for-windows/install-the-xdr-collector-on-windows-using-the-msi
Products: cortex-xdr
Summary: Configure on-premises data collection for Cortex XDR.
> **Note:** **License**
>
> **Note:** Requires the Data Collection add-on.

Use the following workflow to install the XDR Collector using the MSI file.

Before completing this task, ensure that you [create and download a Cortex XDR Collector installation package](../create-an-xdr-collector-installation-package.md) in Cortex XDR.

To install an XDR Collector installation package on Windows using the MSI file.

> **Note:** When the package is executed using the MSI, an installation log is generated in `%TEMP%\MSI<Random characters>.log` by default.

1. With Administrator level privileges, run the MSI file that you downloaded in Cortex XDR on the collector machine. The installer displays a welcome dialog.
2. Click Next.
3. Select I accept the terms in the License Agreement and click Next.
4. Install the XDR Collector. The installer displays the User Account Control dialog box.
5. Click Yes.
6. After you complete the installation, verify that the Cortex XDR Collector can establish a connection with Cortex XDR.

> **Note:** If the XDR Collector does not connect to Cortex XDR, verify your internet connection on the collector machine. If the XDR Collector still does not connect, verify that the installation package has not been removed from the Cortex XDR tenant.
