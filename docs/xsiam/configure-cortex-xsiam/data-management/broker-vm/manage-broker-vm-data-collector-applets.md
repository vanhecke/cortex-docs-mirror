# Manage Broker VM data collector applets

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Broker VM > Manage Broker VM data collector applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/manage-broker-vm-data-collector-applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/data-management/broker-vm/manage-broker-vm-data-collector-applets
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam, data-ingestion
Summary: Manage data collector applets on Cortex XSIAM Broker VMs.

Learn more about managing your Broker VM data collector applets from the Broker VMs page.

After you activate a Broker VM data collector applet, you can make additional changes as needed to the specific applet configured on the Broker VM or cluster. Select **Settings** → **Configurations** → **Data Broker** → **Broker VMs** to view detailed information regarding your registered Broker VMs in either the **Brokers** or **Clusters** tab. To modify a configuration, left-click the Broker VM applet in the **APPS** column to display the data collector applet settings and view detailed information regarding your applet. For more information on configuring these specific applets, see [Broker VM data collector applets](../../cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets.md).

> **Note:** #### Note
>
> **Note:** * Activating an applet on the broker may take several minutes depending on applet and network bandwidth.
> * For more information on the Broker VM applet connectivity status, see [Manage Broker VM](manage-broker-vm.md).

### Configuration options available for all Broker VM data collector applets

The following options are available to select for all data collector applets:

* **Configure**: Enables you to redefine the Broker VM data collector configurations.
* **Deactivate**: Disables the Broker VM data collector. Cortex XSIAM provides the ability to maintain the Broker VM applet configurations whenever an applet is deactivated. This ensures that whenever the applet is reactivated the saved configuration is restored. When the dialog box is displayed to confirm deactivating the Broker VM data collector applet, leave the Save applet configuration checkbox selected (default) to maintain the applet configuration; otherwise, if this checkbox is unmarked, the applet configuration is deleted.
* **Update**: Initiates a manual upgrade for the specific applet. This option is only visible in the applet hovering menu when a new version is available.

### Configuration options available to specific Broker VM data collector applets

The following additional options are only available to specific Broker VM data collector applets:

* Network Mapper:
  * Scan Now: Initiates a scan.
* Windows Event Collector:
  * Collection Configuration: Enables you to view or edit existing events or add new events to the collect.
