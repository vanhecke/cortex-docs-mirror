# Activate Network Mapper
> Configure the Network Mapper applet for Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-network-mapper, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-network-mapper, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-network-mapper

[only XSIAM]

**Note:**
This feature is included with an Enterprise Runtime Security, Cortex XSIAM Enterprise, Cortex XSIAM Premium, or Cloud Runtime Security license.

**Warning:**
After you have configured and registered your Broker VM, you can choose to activate the Network Mapper application.

[/only]

[only XDR]

**Note:**
**License**

Requires a Cortex XDR license that has endpoints, Cortex Cloud Runtime Security, or the Data Collection add-on.

[/only]

[only XDR CLOUD-RT]

### Prerequisite

After you have configured and registered your Broker VM, you can choose to activate the Network Mapper application.

[/only]

The Network Mapper allows you to scan your network to detect and identify unmanaged hosts in your environment according to defined IP address ranges. The Network Mapper configurations are used to locate unmanaged assets that appear in the Assets table. For more information, see [All assets](../../../../detect-investigate-and-respond-to-threats/asset-management/all-assets.md).

1. Select **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
2. Do one of the following:
   * On the **Brokers** tab, find the Broker VM, and in the **APPS** column, left-click **Add** → **Network Mapper**.
   * On the **Clusters** tab, find the Broker VM, and in the **APPS** column, left-click **Add** → Network Mapper.
3.  In the **Activate Network Mapper** window, define the following parameters:

[only XSIAM XDR]

| Field | Description |
|---|---|
| Scan Method | Select the either ICMP echo or TCP SYN scan method to identify your network hosts. When selecting TCP SYN you can enter single ports and ranges together, for example **`80-83, 443`**. |
| Scan Requests per Second | Define the maximum number of scan requests you want to send on your network per second. By default, the number of scan requests are defined as 1000.
Each IP address range can receive multiple scan requests based on it's availability.
|
| Scanning Scheduler | Define when you want to run the network mapper scan. You can select either daily, weekly, or monthly at a specific time. |
| Scanned Ranges | Select from the list of exiting IP address ranges to scan. Make sure to [icon: network mapper enter] after each selection.
IP address ranges are displayed according to what you defined as your Network Parameters.
|
4.  **Activate** the applet.

[/only]

[only CLOUD-RT]

| Field | Description |
|---|---|
| Scan Method | Select the either ICMP echo or TCP SYN scan method to identify your network hosts. When selecting TCP SYN you can enter single ports and ranges together, for example **`80-83, 443`**. |
| Scan Requests per Second | Define the maximum number of scan requests you want to send on your network per second. By default, the number of scan requests are defined as 1000.
Each IP address range can receive multiple scan requests based on it's availability.
|
| Scanning Scheduler | Define when you want to run the network mapper scan. You can select either daily, weekly, or monthly at a specific time. |
| Scanned Ranges | Select from the list of exiting IP address ranges to scan. Make sure to [[icon: network mapper enter]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/VCjuKTJTAMzK0ZPB8J~ndQ-5CAbsl8idaK8R43ZLhoTOw) after each selection.
IP address ranges are displayed according to what you defined as your Network Parameters.
|
4.  Activate the applet.

[/only]

    After a successful activation, the **APPS** field displays **Network Mapper** with a green dot indicating a successful connection.
5.  In the **APPS** field, left-click the **Network Mapper** connection to view the following scan and applet metrics:

    **Scan Details**

[only XSIAM]

| Field | Description |
|---|---|
| Connectivity Status | Whether the applet is connected to Cortex XSIAM . |
| Scan Status | State of the scan. |
| Scan Start Time | Timestamp of when the scan started. |
| Scan Duration | Period of time in minutes and seconds the scan is running. |
| Scan Progress | How much of the scan has been completed in percentage and IP address ratio. |
| Detected Hosts | Number of hosts identified from within the IP address ranges. |
| Scan Rate | Number of IP addresses scanned per second. |

[/only]

[only XDR CLOUD-RT]

| Field | Description |
|---|---|
| Connectivity Status | Whether the applet is connected to Cortex. |
| Scan Status | State of the scan. |
| Scan Start Time | Timestamp of when the scan started. |
| Scan Duration | Period of time in minutes and seconds the scan is running. |
| Scan Progress | How much of the scan has been completed in percentage and IP address ratio. |
| Detected Hosts | Number of hosts identified from within the IP address ranges. |
| Scan Rate | Number of IP addresses scanned per second. |

[/only]

    **Applet Metrics**

    **Resources**: Displays the amount of CPU, Memory, and Disk space the applet is using.
6.  Manage the Network Mapper.

[only XSIAM]

    After the Network Mapper has been activated, left-click the **Network Mapper** connection in the **APPS** column to display the Network Mapper settings, and select:

    * **Configure** to redefine the Network Mapper configurations.
    * **Scan Now** to initiate a scan.
    * **Deactivate** to disable the network mapper.

[/only]

[only XDR CLOUD-RT]

    After the network mapper has been activated, left-click the Network Mapper connection in the APPS column to display the Network Mapper settings, and select:

    * Configure to redefine the network mapper configurations.
    * Scan Now to initiate a scan.
    * Deactivate to disable the network mapper.

[/only]
