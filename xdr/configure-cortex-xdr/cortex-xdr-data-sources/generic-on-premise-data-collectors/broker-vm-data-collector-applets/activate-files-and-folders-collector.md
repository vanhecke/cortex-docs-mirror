---
description: Configure on-premises data collection for Cortex XDR.
tags:
  - cortex-xdr
---

# Activate Files and Folders Collector

{% hint style="info" %}
**License**

* Requires a Data Collection add-on.
* This data source is only available in your tenant if the tenant was activated before October 1, 2025 with an active Data Collection add-on.
{% endhint %}

The Broker VM provides a Files and Folders Collector applet that enables you to monitor and collect logs from files and folders in a network share for a Windows or Linux directory, directly to your log repository for query and visualization purposes. The Files and Folders collector applet only starts to collect files that are more than 256 bytes and is only supported with a Network File System version 4 (NFSv4). After you activate the Files and Folders Collector applet, you can collect files as datasets (**`<Vendor>_<Product>_raw`**) by defining the following.

* Details of the folder path on the network share containing the files that you want to monitor and upload to Cortex XDR.
* Settings related to the list of files to monitor and upload to Cortex XDR, where the log format is either Raw (default), JSON, CSV, TSV, PSV, CEF, LEEF, Corelight, or Cisco.

{% hint style="info" %}
**Note**

Cortex XDR only supports ingestion of files encoded in UTF-8 format.
{% endhint %}

### Prerequisite

* [Set up and configure Broker VM](../../../data-management/broker-vm/set-up-and-configure-broker-vm).
* Know the complete path to the files and folders that you want Cortex XDR to monitor.
* Ensure that the user permissions for the network share include the ability to rename and delete files in the folder that you want to configure collection.

### How to activate the Files and Folders Collector

1. Select Settings → Configurations → Data Broker → Broker VMs.
2. Do one of the following:
   * On the Brokers tab, find the Broker VM, and in the APPS column, left-click Add → Files and Folder Collector.
   * On the Clusters tab, find the Broker VM, and in the APPS column, left-click Add → Files and Folder Collector.
3.  Configure the Files and Folder Collector settings.

    **Shared Folder Connection**

| Field           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Folder Path     | <p>Specify the path to the files and folders that you want Cortex XDR to monitor continuously to collect the files. The following formats are available based on the type of computer you are using:</p><ul><li><strong>Windows</strong>: <code>&#x26;#x3C;hostname>&#x26;#x3C;shared_folder></code> or <code>smb://&#x3C;hostname>/&#x3C;shared_folder></code></li><li><strong>Linux</strong>: <code>/&#x3C;srv>/&#x3C;shared_folder></code> or <code>nfs://&#x3C;srv>/&#x3C;shared_folder></code></li></ul><p><strong>Note</strong></p><p>When using the Linux file share, including the Linux share with NFS, a Username and Password are not required, so these fields are grayed out in the screen.</p> |
| Recursive       | Select this checkbox to configure the Files and Folders Collector applet to recursively examine any subfolders for new files as long as the folders are readable. This is not configured by default. Recursive collection is limited to a maximum of 10 subfolders.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Username        | Specify the username to access the shared resource using a User Principal Name (UPN) format.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Password        | Specify the password to access the shared resource.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Test Connection | Select to validate the connection and permissions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

File and Folder Settings

| Field                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mode                          | <p>Select the mode to use for collecting data. The settings displayed change depending on your selection.</p><ul><li>Tail: Continuously monitors the files for new data (default). The collector adds the new data from the files to the dataset.</li><li><p>Batch: Reads the files automatically at user determined intervals, updates the lookup datasets, and then renames or deletes the uploaded source files. Renaming or deleting the read source files ensures that the collector always reads the most up-to-date file. Depending on the Storage Method, the collector can Append the new data from the files to the dataset or completely Replace the data in the dataset.</p><p>In Batch mode, the Files and Folders Collector supports collecting logs from a network share for a maximum file size of 500 MB.</p></li></ul> |
| Collect Every                 | This option is only displayed in Batch Mode. Specify the execution frequency of collection by designating a number and then selecting the unit as either Minutes, Hours, or Days.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| After Files Uploaded          | This option is only displayed in Batch Mode. Select what to do with the files after they are uploaded to the Cortex XDR server. You can Rename files with a suffix (default) or you can Delete files. When renaming, the suffix is added to the end of the original file name using the format `<file name>.<suffix>`, which becomes the new name of the file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Include                       | <p>Specify the files and folders that must match to be monitored by Cortex XSIAM. Multiple values are allowed with commas separating the values and are case-sensitive.</p><p>Allowed wildcard:</p><ul><li>'?' matches a single alphabet character in a specific position.</li><li>'<em>' matches any character or set of characters, including no character.</em></li></ul><p><em><code>log</code></em><code>.jsonlog*.json</code> includes any JSON file starting with 'log'.</p><p><br></p>                                                                                                                                                                                                                                                                                                                                           |
| Exclude (Optional)            | <p>Specify the files and folders that must match to not be monitored by Cortex XSIAM . Multiple values are allowed with commas separating the values.</p><p>Allowed wildcard:</p><ul><li>'?' matches a single alphabet character in a specific position.</li><li>'<em>' matches any character or set of characters, including no character.</em></li></ul><p><code>.backup</code> excludes any file ending with '.backup'.</p><p><br></p>                                                                                                                                                                                                                                                                                                                                                                                                |
| Log Format                    | <p>Select the Log Format from the list as either Raw (default), JSON, CSV, TSV, PSV, CEF, LEEF, Corelight, or Cisco. This setting defines the parser used to parse all the processed files as defined in the Include and Exclude fields, regardless of the file names and extension. For example, if the Include field is set <strong><code>*</code></strong> and the Log Format is JSON, all files (even those named <strong><code>file.log</code></strong>) in the specified folder are processed by the Files and Folders Collector as JSON, and any entry that does not comply with the JSON format are dropped.</p><p>When uploading JSON files, Cortex XSIAM only parses the first level of nesting and only supports single line JSON format, such that every new line means a separate entry.</p>                                |
| # of Lines to Skip (Optional) | <p>Specify the number of lines to skip at the beginning of the file. This is set to 0 by default.</p><p>Use this option only in cases where your files contain some sort of "header" lines, such as a general description, an introduction, a disclaimer, or similar, and you want to skip ingesting them. The Lines to Skip are not part of the file format. For example, in CSV files, there is no need to skip lines.</p>                                                                                                                                                                                                                                                                                                                                                                                                             |

**Data Source Mapping**

| Field              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Storage Method     | <p>This option is only displayed in Batch Mode. Specify whether to Append the read data to the dataset, or to Replace all the data in the dataset with the newly read data.</p><ul><li>Append: This mode is useful for log files where you want to keep all the log info from before.</li><li><p>Replace: This mode is useful for adding inventory data from CSV and JSON files which include properties, for example, a list of machines, a list of users, or a mapping of endpoints to users to create a lookup dataset. In each data collection cycle, the new data completely replaces the existing data in the dataset. You can use the records from the lookup datasets for correlation and enrichment through parsing rules, correlation rules, and queries.</p><ul><li>When the storing method is Replace, the maximum size for the total data to be imported into a lookup dataset is 30 MB each time the data is fetched.</li><li>The inventory data ingested using the Files and Folders collector is counted towards license utilization.</li><li>When you use a JOINT function with a lookup table in a query or correlation rule, make sure you configure the conflict strategy to point to the raw dataset. This ensures that the system fields are taken from the raw dataset and not from the lookup table.</li></ul></li></ul> |
| Target Dataset     | <p>This option is only displayed in Batch Mode when the storing method is Replace. Select the name of an existing Lookup dataset or create a new Lookup dataset by specifying the name.</p><p>When you create a new target dataset name, specify a name that will be more meaningful for your users when they query the dataset. For example, if the original file name is <code>accssusr.csv</code>, you can save the dataset as <code>access_per_users</code>.</p><p>Dataset names can contain special characters from different languages, numbers (<code>0-9</code>) and underscores (<code>_</code>). You can create dataset names using uppercase characters, but in queries, dataset names are always treated as if they are lowercase.</p><ul><li>You can't specify a file name that's the same as a system file name.</li><li>The name of a dataset created from a <em>tsv</em> file must always include the extension. If the original file name is mrkdptusrsnov23.tsv, you can name save the dataset with the name marketing_dept_users_Nov_2023.tsv.</li></ul>                                                                                                                                                                                                                                                                      |
| Vendor and Product | <p>Specify the Vendor and Product for the type of data being collected. The vendor and product are used to define the name of your Cortex Query Language (XQL) dataset (<code>&#x3C;Vendor>_&#x3C;Product>_raw</code>).</p><p>The Vendor and Product defaults to Auto-Detect when the Log Format is set to CEF or LEEF.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

Generate Preview

Select Generate Preview to display up to 10 rows from the first file and Preview the results. The Preview works based on the Files and Folders Collector settings, which means that if all the files that were configured to be monitored were already processed, then the Preview returns no records.

4. (Optional) Click Add Connection to define another Files and Folders connection for collecting logs from files and folders in a shared resource. 5. (Optional)
5. Other available options.\
   As needed, you can return to your Files and Folders Collector settings to manage your connections. Here are the actions available to you:

* Edit the connection name by hovering over the default Collection name, and selecting the edit icon to edit the text.
* Disable/Enable a connection by hovering over the top area of the connection section, on the opposite side of the connection name, and selecting the applicable button.
* Delete a connection by hovering over the top area of the connection section, on the opposite side of the connection name, and selecting the delete icon. You can only delete a connection when you have more than one connection configured. Otherwise, this icon is not displayed.

6.  Activate the Files and Folders Collector applet.

    After a successful activation, the APPS field displays File with a green dot indicating a successful connection.
7.  (Optional) To view metrics about the Files and Folders, left-click the File connection in the APPS field for your Broker VM.

    Cortex XDR displays Resources, including the amount of CPU, Memory, and Disk space the applet is using.
8.  Manage the Files and Folders Collector.

    After you activate the Files and Folders Collector, you can make additional changes as needed. To modify a configuration, left-click the File connection in the APPS column to display the Files and Folder Collector settings, and select:

    * Configure to redefine the Files and Folders Collector configurations.
    * Deactivate to disable the Files and Folders Collector.

\
<br>

6\. Activate the Files and Folders Collector applet.

```
After a successful activation, the APPS field displays File with a green dot indicating a successful connection.
```

7\. (Optional) To view metrics about the Files and Folders, left-click the File connection in the APPS field for your Broker VM.

```
Cortex XDR displays Resources, including the amount of CPU, Memory, and Disk space the applet is using.
```

8\. Manage the Files and Folders Collector.

```
After you activate the Files and Folders Collector, you can make additional changes as needed. To modify a configuration, left-click the File connection in the APPS column to display the Files and Folder Collector settings, and select:

* Configure to redefine the Files and Folders Collector configurations.
* Deactivate to disable the Files and Folders Collector.
```

<br>

#### [Generate Preview](#UUID-dd09f4ec-9e07-a04e-d994-d8f310d15001_sidebar-idm23438954135748_body)

Select Generate Preview to display up to 10 rows from the first file and Preview the results. The Preview works based on the Files and Folders Collector settings, which means that if all the files that were configured to be monitored were already processed, then the Preview returns no records.

4. (Optional) Click Add Connection to define another Files and Folders connection for collecting logs from files and folders in a shared resource.
5. (Optional) Other available options. As needed, you can return to your Files and Folders Collector settings to manage your connections. Here are the actions available to you:
   * Edit the connection name by hovering over the default Collection name, and selecting the edit icon to edit the text.
   * Disable/Enable a connection by hovering over the top area of the connection section, on the opposite side of the connection name, and selecting the applicable button.
   * Delete a connection by hovering over the top area of the connection section, on the opposite side of the connection name, and selecting the delete icon. You can only delete a connection when you have more than one connection configured. Otherwise, this icon is not displayed.
6. Activate the Files and Folders Collector applet. After a successful activation, the APPS field displays File with a green dot indicating a successful connection.
7. (Optional) To view metrics about the Files and Folders, left-click the File connection in the APPS field for your Broker VM.Cortex XDR displays Resources, including the amount of CPU, Memory, and Disk space the applet is using.
8. Manage the Files and Folders Collector. After you activate the Files and Folders Collector, you can make additional changes as needed. To modify a configuration, left-click the File connection in the APPS column to display the Files and Folder Collector settings, and select:
   * Configure to redefine the Files and Folders Collector configurations.
   * Deactivate to disable the Files and Folders Collector.
