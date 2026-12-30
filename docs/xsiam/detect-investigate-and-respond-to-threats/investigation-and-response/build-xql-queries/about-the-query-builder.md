# About the Query Builder

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Build XQL queries > About the Query Builder
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/about-the-query-builder
Products: cortex-xsiam
Summary: Understand how Query Builder supports XQL queries and data analysis in Cortex XSIAM.
XQL Search aids in the detection of threats by allowing you to search for indicators of compromise and suspicious patterns within data sources. It assists in expanding case investigations by identifying related events and entities, such as activities associated with specific user accounts or network lateral movement. In addition, XQL Search enables data analytics on suspected threats, helping organizations analyze large volumes of data to identify trends, anomalies, and correlations that may indicate potential security issues.

To support investigation and analysis, you can search all of the data ingested by Cortex XSIAM by creating queries in XQL Search. You can create queries that investigate leads, expose the root cause of an issue, perform damage assessment, and hunt for threats from your data sources.

Cortex XSIAM provides different options in XQL Search for creating queries:

*   XQL (Build your own queries)

    You can use the Cortex Query Language (XQL) to build complex and flexible queries that search specific datasets or presets, or the entire Cortex Data Model (XDM). With XQL Search, you create queries based on stages, functions, and operators. To help you build your queries, Cortex XSIAM provides tools in the interface that provide suggestions as you type, or you can look up predefined queries, common stages and examples. For more information, see [How to build XQL queries](how-to-build-xql-queries.md).

    > **Note:**
> NoteSchema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query, and can appear with a slight delay.

    > **Note:**
> TipWhen creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion commands and definitions.
> - Select an auto-suggestion command by pressing either the **Enter** or **Tab** key.
> - Press **Shift**+**Enter** to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the **Esc** key.

*   Query Builder templates (No XQL knowledge required)

    You can use the Query Builder templates to access your data without prior XQL knowledge. The templates include predefined filtering fields and key fieldsets, and can include any field from the XDM schema.

    As the templates are also based on XQL, you can also translate your template queries into XQL. With this flexibility, you can enrich the basic queries created by templates for more detailed investigation, or use the templates as a starting point for creating complex queries with full XQL functionality. For more information, see [Query Builder templates](query-builder-templates.md).
* Graph Search to build queries to search assets, findings, and their contextual data. For more information, see [How to build Graph Search queries?](../../../reference-and-developer-docs/graph-search/how-to-build-graph-search-queries.md).

> **Note:** ### Tip
>
> **Note:** If you prefer to use **Legacy mode**, on the **Query Templates** page, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**. In Legacy mode, queries search predefined datasets only. To search the full XDM, switch back to **Default mode**. For more information, see [Legacy Query Builder](legacy-query-builder.md).
