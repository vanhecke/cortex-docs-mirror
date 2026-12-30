# Install the XDR Collector on Windows using Msiexec

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Generic on-premise data collectors > XDR Collectors > Manage XDR Collectors > Install the XDR Collector installation package for Windows > Install the XDR Collector on Windows using Msiexec
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/xdr-collectors/manage-xdr-collectors/install-the-xdr-collector-installation-package-for-windows/install-the-xdr-collector-on-windows-using-msiexec
Products: cortex-xsiam
Summary: Install an XDR Collector with Msiexec for Cortex XSIAM.
Msiexec provides full control over the installation process and allows you to install, modify, and perform operations on a Windows Installer from the command line interface (CLI). You can also use Msiexec to log any issues encountered during installation.

You can also use Msiexec in conjunction with a System Center Configuration Manager (SCCM), Altiris, Group Policy Object (GPO), or other MSI deployment software to install the XDR Collector on multiple collector machines for the first time.

When you install the XDR Collector with Msiexec, you must install the XDR Collector per-machine and not per-user.

Although Msiexec supports additional options, the XDR Collectors installers support only the options listed here. For example, with Msiexec, the option to install the software in a non-standard directory is not supported—you must use the default path.

The following parameters apply to the initial installation of the XDR Collector on the collector machine.

Use the following command to install the package quietly, change the data path, add proxies, and create an installation log:

`/i <installer path>\<installer file name>.msi DATA_PATH=<Path> PROXY_LIST=<address or list> /quiet /l*v <installation log path>`

For example:

`msiexec /i c:\install\XDRCollector-Win_x64.msi DATA_PATH=c:\data PROXY_LIST=2.2.2.2:8888,1.1.1.1:8080 /quiet /l*v c:\installlog.txt`

Use the following properties as needed:

* `LOG_LEVEL`: Sets the level of logging for the XDR Collector log (`INFO`, `DEBUG`, `ERROR`, or `TRACE`).
* `LOG_MAX_BYTES`: Sets the maximum log size in bytes.
* `LOG_BACKUP_COUNT`: Sets the number of cycling logs for the XDR Collector.

For network configuration:

* `PROXY_LIST`: Specifies a proxy address or name. Add a comma-separated list, such as `2.2.2.2:8888,1.1.1.1:8080`.
* `PROVISIONING_SERVER`: Specifies the provisioning server address.
* `ELB_ADDRESS`: Specifies the load balancer for a new XDR Collector installation.

For storage configuration:

* `LOG_PATH`: Specifies the path for XDR Collector, Filebeat, and Winlogbeat logs.
* `DATA_PAT`**`H`:** Specifies the path for persistence, content, Filebeat application data, Winlogbeat application data, and transaction data.

The installer also supports the `DISTRIBUTION_ID` property.

Before completing this task, ensure that you [create and download a Cortex XDR Collector installation package](../create-an-xdr-collector-installation-package.md) in Cortex XSIAM.

To install XDR Collectors using Msiexec:

1. Use one of the following methods to open a command prompt as an administrator.

* Select Start → All Programs Accessories. Right-click Command Prompt and Run as administrator.
* Select Start. In the Start Search box, type `cmd`. Then, to open the Command Prompt as an administrator, press CTRL+SHIFT+ENTER.

2. Run the `msiexec` command followed by one or more supported options and properties. For example:`msiexec /i XDRCollector-Win_x64.msi DATA_PATH=c:\data PROXY_LIST=2.2.2.2:8888,1.1.1.1:8080 /quiet /l*v c:\installlog.txt`
