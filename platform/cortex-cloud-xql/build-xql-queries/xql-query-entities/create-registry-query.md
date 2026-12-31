# Create registry query
> Create registry queries in Cortex to investigate registry activity.
Applies to: CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-registry-query.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder/create-registry-query.md`; XDR `../../../reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/legacy-query-builder/create-registry-query.md`; XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/legacy-query-builder/create-registry-query.md`; XSIAM `../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-registry-query~xsiam.md`
src: cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/xql-query-entities/create-registry-query, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-registry-query

From XQL Search, you can investigate connections between registry activity, processes, and endpoints.

Some examples of a registry query you can run include:

* Modified registry keys on specific endpoints.
* Registry keys related to process activity that exist on specific endpoints.

### How to build a registry query

1. From Cortex, select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **REGISTRY**.
3. Enter the search criteria for the registry events query.
   * Registry action: Select the type or types of registry actions you want to search: **Key Create**, **Key Delete**, **Key Rename**, **Value Set**, or **Value Delete**.
   *   Registry attributes: Define any additional registry attributes for which you want to search. By default, Cortex will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Attributes are:

       *   **KEY NAME**: Registry key name.

           Ensure the **KEY NAME** is entered as a real registry key name, and not as a symbolic link. Otherwise, the query will not retrieve results.
**Example**
Instead of `HKEY_LOCAL_MACHINE\System\CurrentControlSet`, which is a symbolic link, use `KEY_LOCAL_MACHINE\System\ControlSet001`.
**Example**
Instead of `HKEY_CURRENT_USER`, use `HKEY_USERS&#x26;#x3C;SID>`, where SID is either a SID of the current user or an asterisk (`*`) to represent any SID.

       * **DATA**: Registry key data value.
       * **KEY PREVIOUS NAME**: Name of the registry key before modification.
       * **VALUE NAME**: Registry value name.

[shared B0052]

    Specify one or more attributes for the source.

[shared B0053]

    * **NAME**: Name of the parent process.
    * **PATH**: Path to the parent process.
    * **CMD**: Command-line used to initiate the process including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **SIGNER**: Entity that signed the certificate of the parent process.
    * **PID**: Process ID of the parent process.
    * **Run search for process, Causality, and OS actors**: The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the Cortex XDR agent identified as being responsible for initiating the process tree. The OS actor is the parent process that creates an OS process on behalf of a different indicator. By default, this option is enabled to apply the same search criteria to initiating processes. To configure different attributes for the parent or initiate the process, clear this option.
5.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

[shared B0054 B0055 B0056 B0057 B0058]

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).
