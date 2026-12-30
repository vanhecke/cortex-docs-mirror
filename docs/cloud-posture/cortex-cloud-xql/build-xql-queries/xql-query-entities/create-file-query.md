# Create file query

Path: Cortex Cloud Posture Management > Cortex Cloud XQL > Build XQL queries > XQL query entities > Create file query
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/xql-query-entities/create-file-query
Products: cortex-cloud-posture, cortex-cloud
Summary: Create file queries in Cortex Cloud Posture Management to investigate file activity.
From **XQL Search**, you can investigate connections between file activity and endpoints. It searches your logs and endpoint data for the file activity that you specify. To search for files on endpoints instead of file-related activity, build an XQL query. For more information, see [How to build XQL queries](../../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries.md).

Some examples of file queries you can run include:

* Files modified on specific endpoints.
* Files related to process activity that exist on specific endpoints.

### How to build a file query

1. From Cortex Cloud, select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **FILE**.
3. Enter the search criteria for the file events query.
   * File activity: Select the type or types of file activity you want to search: **All**, **Create**, **Read**, **Rename**, **Delete**, or **Write**.
   *   File attributes: Define any additional process attributes for which you want to search. Use a pipe (**`|`**) to separate multiple values (for example **`notepad.exe|chrome.exe`**). By default, Cortex Cloud will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Attributes are:

       * **NAME**: File name.
       * **PATH**: Path of the file.
       * **PREVIOUS NAME**: Previous name of a file.
       * **PREVIOUS PATH**: Previous path of the file.
       * **MD5**: MD5 hash value of the file.
       * **SHA256**: SHA256 hash value of the file.
       * **ACTION_DISK_DRIVER_NAME**: The driver where the file was created.
       * **FILE_SYSTEM_TYPE**: Operating system type where the file was run.
       * **ACTION_IS_VFS**: Denotes if the file is on a virtual file system on the disk. This is relevant only for files that are written to disk.
       * **DEVICE TYPE**: Type of device used to run the file: Unknown, Fixed, Removable Media, CD-ROM.
       * **DEVICE SERIAL NUMBER**: Serial number of the device type used to run the file.

       To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (Optional) Limit the scope to a specific acting process:

    Select **+PROCESS** and specify one or more of the following attributes for the acting (parent) process.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.

    * **NAME**: Name of the parent process.
    * **PATH**: Path to the parent process.
    * **CMD**: Command-line used to initiate the process, including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **SIGNER**: Entity that signed the certificate of the parent process.
    * **PID**: Process ID of the parent process.
    * **Run search for process, Causality, and OS actors**—The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the Cortex XDR agent identified as being responsible for initiating the process tree. The OS actor is the parent process that creates an OS process on behalf of a different indicator. By default, this option is enabled to apply the same search criteria to initiating processes. To configure different attributes for the parent or initiate the process, clear this option.
5.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

    Select **+Host** and specify one or more of the following attributes:

    *   **HOST**: **HOST NAME**, **HOST IP** address, **HOST OS**, **HOST MAC ADDRESS**, or **INSTALLATION TYPE**.

        **INSTALLATION TYPE** can be either Cortex XDR agent or Data Collector.
    * **PROCESS**: **NAME**, **PATH**, **CMD**, **MD5**, **SHA256**, **USER NAME**, **SIGNATURE**, or **PID**.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.
6.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
7.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or **Run** to run the query immediately and view the results in the **Query Center**.

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).
