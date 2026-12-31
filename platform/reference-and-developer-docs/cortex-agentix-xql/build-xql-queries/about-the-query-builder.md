# About the Query Builder
> Learn how Query Builder supports threat detection and data analysis in Cortex.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/about-the-query-builder, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/about-the-query-builder

XQL Search aids in the detection of threats by allowing you to search for indicators of compromise and suspicious patterns within data sources. It assists in expanding case investigations by identifying related events and entities, such as activities associated with specific user accounts or network lateral movement. In addition, XQL Search enables data analytics on suspected threats, helping organizations analyze large volumes of data to identify trends, anomalies, and correlations that may indicate potential security issues.

To support investigation and analysis, you can search all of the data ingested by Cortex by creating queries in XQL Search. You can create queries that investigate leads, expose the root cause of an issue, perform damage assessment, and hunt for threats from your data sources.

Cortex provides different options in XQL Search for creating queries:

*   XQL (Build your own queries)

    You can use the Cortex Query Language (XQL) to build complex and flexible queries that search specific datasets or presets, or the entire Cortex Data Model (XDM). With XQL Search, you create queries based on stages, functions, and operators. To help you build your queries, Cortex provides tools in the interface that provide suggestions as you type, or you can look up predefined queries, common stages and examples. For more information, see [How to build XQL queries](how-to-build-xql-queries.md).

[only XSIAM]

    Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query, and can appear with a slight delay.

### Tip
When creating XQL queries, you can:

[/only]

[only AGENTIX]

    Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query, and can appear with a slight delay.
When creating XQL queries, you can:

[/only]

- Use the up and down arrow keys to navigate through the auto-suggestion commands and definitions.

[shared B0015 B0016 B0017]

*   Query Builder templates (No XQL knowledge required)

    You can use the Query Builder templates to access your data without prior XQL knowledge. The templates include predefined filtering fields and key fieldsets, and can include any field from the XDM schema.

[only XSIAM]

    As the templates are also based on XQL, you can also translate your template queries into XQL. With this flexibility, you can enrich the basic queries created by templates for more detailed investigation, or use the templates as a starting point for creating complex queries with full XQL functionality. For more information, see [Query Builder templates](query-builder-templates.md).
* Graph Search to build queries to search assets, findings, and their contextual data. For more information, see [How to build Graph Search queries?](../../graph-search/how-to-build-graph-search-queries.md).

**Note:**
### Tip

If you prefer to use **Legacy mode**, on the **Query Templates** page, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**. In Legacy mode, queries search predefined datasets only. To search the full XDM, switch back to **Default mode**. For more information, see [Legacy Query Builder](legacy-query-builder.md).

[/only]

[only AGENTIX]

    As the templates are also based on XQL, you can also translate your template queries into XQL. With this flexibility, you can enrich the basic queries created by templates for more detailed investigation, or use the templates as a starting point for creating complex queries with full XQL functionality. For more information, see [Query Builder templates](query-builder-templates.md).

**Note:**
If you prefer to use **Legacy mode**, on the **Query Templates** page, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**. In Legacy mode, queries search predefined datasets only. To search the full XDM, switch back to **Default mode**. For more information, see [Legacy Query Builder](legacy-query-builder.md).

[/only]
