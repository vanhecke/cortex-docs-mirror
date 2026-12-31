# Create Parsing Rules
> Create custom Parsing Rules for Cortex data.
Applies to: XSIAM XDR
Topics: parsing-and-mapping
src: cortex-xsiam/configure-cortex-xsiam/data-management/parsing-rules/create-parsing-rules, cortex-xdr/configure-cortex-xdr/data-management/parsing-rules/create-parsing-rules

[only XDR]

**Note:**
### License

Requires a Data Collection add-on.

[/only]

**Warning:**
### Prerequisite

[shared B0039]

[only XSIAM]

Cortex XSIAM provides a number of default Parsing Rules that you can easily override or extend as required using XQL and additional custom syntax that is specific to creating Parsing Rules. Before creating your own Parsing Rules, we recommend you review the following:

* [Parsing Rules editor views](parsing-rules-editor-views.md)
* [Parsing Rules file structure and syntax](parsing-rules-file-structure-and-syntax.md)

[/only]

[only XDR]

Cortex XDR provides a number of default Parsing Rules that you can easily override as required using XQL and additional custom syntax that is specific to creating Parsing Rules. Before creating your own Parsing Rules, we recommend you review the following:

* Parsing Rules editor views
* [Parsing Rules file structure and syntax](../../../configure-cortex-xdr/data-management/parsing-rules/parsing-rules-file-structure-and-syntax.md)

[/only]

**Note:**
### Important

When creating Parsing Rules, the `_time` field is a mandatory field. If the field is null or invalid, the `_insert_time` field is used instead. This field can be automatically parsed depending on the type of data being ingested. For example, for CEF or LEEF logs, the parser first tries to ingest timestamps from these fields in the following order: `rt`, `start`, `end`, and `_insert_time`.

How to create Parsing Rules

1. In Cortex, select Settings → Configurations → Data Management → **Parsing Rules**.
2.  Select the Parsing Rules editor view for writing your Parsing Rules.

    You can select one of the following views.

    * **User Defined**: Leave the default view open and write your Parsing Rules directly in the editor.
    * **Default Rules**: Select this view to understand which parsing rules are provided by default with Cortex in read-only mode.
    * **Both**: Select this view to see the Parsing Rules editor as well as the default rules as you write your Parsing Rules.
    * **Simulate**: Select this view to test your Parsing Rules on actual logs and validate their outputs as you write your Parsing Rules.
3. Write your Parsing Rules using XQL syntax and the syntax specific for Parsing Rules.
4.  (Optional) Test your Parsing Rules on actual logs and validate their outputs using the **Simulate** view.

[only XSIAM]

    You need Cortex XSIAM administrator or Instance Administrator permissions to access the **Simulate** view and perform these tests.

[/only]

[only XDR]

### Note
You need Cortex XDR administrator or Instance Administrator permissions to access the **Simulate** view and perform these tests.

[/only]

    1. Select the **Simulate** view.
    2. For the **User defined** rules that you want to test, select the logs from the **XQL Samples** listed that you want to use to simulate the rule. For each **Vendor** and **Product**, up to 5 different samples are available to choose from.
    3.  **Simulate** the rules based on the logs selected.

        You can also pivot (right-click) any of the logs that you’ve selected to **Simulate** the rules.
    4.  Review the results in the **Logs output** table to determine if your **User defined** rules are fine or need further changes.

        The **Logs output** table displays the following columns per dataset at the bottom of the window.

[only XSIAM]

        * **Dataset**: Displays the applicable dataset name and a line number associated with this dataset in the **User defined** rules section.
        * **Vendor**: The vendor associated with this dataset.
        * **Product**: The product associated with this dataset.
        * **Output Logs**: Displays the available output log. When there is no output log to display, the text `Output logs is not available` with the corresponding error message is displayed. When there is no output due to a missing rule in the **User defined** rules section for the logs selected, the text **No output logs. You can change your parsing rules and try again** is displayed.
        * **Input Logs**: Displays the relevant input log with a right-click pivot to **Show diff** between the **Output Logs** and **Input Logs**.
    5. (Optional) Modify your **user-defined** rules and repeat steps #2-4 until you are satisfied with the results.
5. (Optional) Override the default [Parsing Rules raw dataset](parsing-rules-raw-dataset.md).
6. Save your changes.

[/only]

[only XDR]

        * **Dataset**: Displays the applicable dataset name and a line number associated with this dataset in the **User defined** rules section.
        * **Vendor**: The vendor associated with this dataset.
        * **Product**: The product associated with this dataset.
        * **Output Logs**: Displays the available output log. When there is no output log to display, the text `Output logs is not available` with the corresponding error message is displayed. When there is no output due to a missing rule in the **User defined** rules section for the logs selected, the text **No output logs. You can change your parsing rules and try again** is displayed.
        * **Input Logs**: Displays the relevant input log with a right-click pivot to **Show diff** between the **Output Logs** and **Input Logs**.
    5. (Optional) Modify your **User defined** rules and repeat steps #2-4 until you are satisfied with the results.
5. (Optional) Override the default [Parsing Rules raw dataset](parsing-rules-raw-dataset.md).
6. Save your changes.

[/only]
