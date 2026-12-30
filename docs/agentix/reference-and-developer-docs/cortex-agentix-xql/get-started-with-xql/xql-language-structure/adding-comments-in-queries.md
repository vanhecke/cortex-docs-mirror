# Adding comments in queries

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Get started with XQL > XQL Language Structure > Adding comments in queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/xql-language-structure/adding-comments-in-queries
Products: cortex-agentix
Summary: Add comments to XQL queries in Cortex AgentiX.
You can add comments in any section when building a query in Cortex Query Language (XQL).

*   Comments are added on a single line using the following syntax.

    ```sql
     //<comments>
    ```

    For example,

    ```sql
    dataset = playbook_runs
    | filter playbook_status = "failed"
    //Only playbook runs that failed
    ```
*   To write a comment that extends over multiple lines use the following syntax.

    ```sql
    /*multi-line <comments> */
    ```

    For example,

    ```sql
    dataset = playbook_runs
    | filter
    /*multi-line Adding comments is a great thing.
    Here is an example */
    playbook_status = "completed"
    ```
