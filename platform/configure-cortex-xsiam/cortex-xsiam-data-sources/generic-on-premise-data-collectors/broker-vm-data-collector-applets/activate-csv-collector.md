# Activate CSV Collector
> Configure the CSV Collector applet for Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-csv-collector, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-csv-collector, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-csv-collector

[only XDR]

**Note:**
**License**

* Requires a Data Collection add-on.
* This data source is only available in your tenant if the tenant was activated before October 1, 2025 with an active Data Collection add-on.

[/only]

[only CLOUD-RT]

**Note:**
This data source is only available in your tenant if the tenant was activated before October 1, 2025 with an active Data Collection add-on.

[/only]

The Broker VM provides a CSV Collector applet that enables you to monitor and collect CSV (comma-separated values) log files from a shared Windows directory directly to your log repository for query and visualization purposes. After you activate the CSV Collector applet on a Broker VM in your network, you can ingest CSV files as datasets by defining the list of folders mounted to the Broker VM and setting the list of CSV files to monitor and upload to Cortex using a username and password.

### Prerequisite

* [Set up and configure Broker VM](../../../data-management/broker-vm.md).
* Ensure that you share the applicable CSV files.
* Know the complete file path for the Windows directory.

### How to activate the CSV Collector

1. Select Settings → Configurations → Data Broker → Broker VMs.
2. Do one of the following:
   * On the Brokers tab, find the Broker VM, and in the APPS column, left-click Add → CSV Collector.
   * On the Clusters tab, find the Broker VM, and in the APPS column, left-click Add → CSV Collector.
3. Configure your CSV Collector by defining the list of folders mounted to the Broker VM and specifying the list of CSV files to monitor and upload to Cortex. You must also specify a username and password.
   *   **Mounted Folders:** Define the folders mounted onto the Broker VM:

       Define the folders mounted onto the Broker VM:

| Field | Description |
|---|---|
| Folder Path | Specify the complete file path to the Windows directory containing the shared CSV files using the format: `//host/<folder_path>`. For example, `//testenv1pc10/CSVFiles`. |
| Username | Specify the username for accessing the Windows directory. |
| Password | Specify the password for accessing the Windows directory. |

[only XSIAM]

       After you configure the mounted folder details, Add ([icon: plus sign add icon]) details to the applet.
   *   **Mounted CSV Files**

[/only]

[only XDR]

After you configure the mounted folder details, Add ([icon: plus sign add icon]) details to the applet.

[/only]

[only CLOUD-RT]

After you configure the mounted folder details, Add ([[icon: plus sign add icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/vZ1qfcG0HTK2bTTNtPMfiA-5CAbsl8idaK8R43ZLhoTOw)) details to the applet.

[/only]

[only XDR CLOUD-RT]

* **Mounted CSV Files**

[/only]

| Field | Description |
|---|---|
| Folder Path + Name | Select the monitored Windows directory and specify the name of the CSV file. Use a wildcard file search using these characters in the name of the directory, CSV file name, and Path Exclusion.

- `?`: Matches a single char, such as `202?-report.csv`.

[only XSIAM]

- _*: Matches multiple characters, such as `2021-report`_`.csv`, or all CSV files with _`.csv`._

- _****:** Searches all directories and subdirectories. For example, if you want to include all the CSV files in the directory and any subdirectories, use the syntax `//host/&#x3C;folder_path>//`_`.csv`.

Note: When you implement a wildcard file search, ensure that the CSV files share the same columns and header rows as all other logs that are collected from the CSV files to create a single dataset.
|
| Path Exclusion (Optional) | Specify the complete file path for any files from the Windows directory that you do not want included. The same wildcard file search characters are allowed in this field as explained above for the FOLDER PATH +NAME field. For example, if you want to exclude any CSV file prefixed with '`exclude_`' in the directory and subdirectories of `//host/<folder_path>`, use the syntax `//host/<folder_path>/**/exclude_*.csv`. |
| Tags (Optional) | To easily query the CSV data in the database, you can add a tag to the collected CSV data. This tag is appended to the data using the format `<data>_<tag>`. |
| Target Dataset | Either select the target dataset for the CSV data or create a new dataset by specifying the name for the new dataset. |
4. Activate the CSV Collector applet.\
   After a successful activation, the APPS field displays CSV with a green dot indicating a successful connection.\
   Note: The CSV Collector checks for new CSV files every 10 minutes.
5. (Optional) To view metrics about the CSV Collector, left-click the CSV connection in the APPS field for your Broker VM.\
   Cortex XSIAM displays **Resources**, including the amount of **CPU**, **Memory**, and **Disk** space the applet uses.
6. Manage the CSV Collector. After you activate the CSV Collector, you can make additional changes as needed. To modify a configuration, left-click the CSV connection in the APPS column to display the CSV settings, and select:
   * **Configure** to redefine the CSV Collector configurations.
   * **Deactivate** to disable the CSV Collector.

[/only]

[only XDR CLOUD-RT]

- _: Matches either multiple characters, such as `2021-report`_`.csv`, or all CSV files with _`.csv`._

- _**: Searches all directories and subdirectories. For example, if you want to include all the CSV files in the directory and any subdirectories, use the syntax `//host/&#x3C;folder_path>/`**`/`_`.csv`.

### Note When you implement a wildcard file search, ensure that the CSV files share the same columns and header rows as all other logs that are collected from the CSV files to create a single dataset.
|
| Path Exclusion (Optional) | Specify the complete file path for any files from the Windows directory that you do not want included. The same wildcard file search characters are allowed in this field as explained above for the FOLDER PATH +NAME field. For example, if you want to exclude any CSV file prefixed with '`exclude_`' in the directory and subdirectories of `//host/<folder_path>`, use the syntax `//host/<folder_path>/**/exclude_*.csv`. |
| Tags (Optional) | To easily query the CSV data in the database, you can add a tag to the collected CSV data. This tag is appended to the data using the format `<data>_<tag>`. |
| Target Dataset | Either select the target dataset for the CSV data or create a new dataset by specifying the name for the new dataset. |

[/only]

[only XDR]

4. Activate the CSV Collector applet. After a successful activation, the APPS field displays CSV with a green dot indicating a successful connection.

**Note:**
**Note:** The CSV Collector checks for new CSV files every 10 minutes.

5. (Optional) To view metrics about the CSV Collector, left-click the CSV connection in the APPS field for your Broker VM.Cortex XDR displays Resources, including the amount of CPU, Memory, and Disk space the applet is using.
6. Manage the CSV Collector. After you activate the CSV Collector, you can make additional changes as needed. To modify a configuration, left-click the CSV connection in the APPS column to display the CSV settings, and select:

[/only]

[only CLOUD-RT]

4. Activate the CSV Collector applet. After a successful activation, the APPS field displays CSV with a green dot indicating a successful connection. ### Note The CSV Collector checks for new CSV files every 10 minutes.
5. (Optional) To view metrics about the CSV Collector, left-click the CSV connection in the APPS field for your Broker VM.Cortex XDR displays Resources, including the amount of CPU, Memory, and Disk space the applet is using.
6. Manage the CSV Collector. After you activate the CSV Collector, you can make additional changes as needed. To modify a configuration, left-click the CSV connection in the APPS column to display the CSV settings, and select:

[/only]

[only XDR CLOUD-RT]

* Configure to redefine the CSV Collector configurations.
* Deactivate to disable the CSV Collector.

[/only]
