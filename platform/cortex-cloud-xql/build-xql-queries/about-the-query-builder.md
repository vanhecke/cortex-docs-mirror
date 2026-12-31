# About the Query Builder
> The Query Builder facilitates threat detection, case expansion, and data analytics for suspected threats.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/about-the-query-builder, cortex-cloud-runtime-security/cortex-cloud-xql/build-xql-queries/about-the-query-builder

XQL Search aids in the detection of threats by allowing you to search for indicators of compromise and suspicious patterns within data sources. It assists in expanding case investigations by identifying related events and entities, such as activities associated with specific user accounts or network lateral movement. In addition, XQL Search enables data analytics on suspected threats, helping organizations analyze large volumes of data to identify trends, anomalies, and correlations that may indicate potential security issues. XQL Search also provides an interactive and visually intuitive way for you to search assets and findings by their relationship types and map them out in real-time.

To support investigation and analysis, you can search all of the data ingested by Cortex by creating queries in XQL Search. You can create queries that investigate leads, expose the root cause of an issue, perform damage assessment, and hunt for threats from your data sources.

Cortex provides different options in XQL Search for creating queries:

[only CLOUD-PM]

*   XQL Search (Build your own queries)

    You can use the Cortex Query Language (XQL) to build complex and flexible queries that search specific datasets or presets, or the entire `xdr_data` dataset. With XQL Search, you create queries based on stages, functions, and operators. To help you build your queries, Cortex Cloud provides tools in the interface that provide suggestions as you type, or you can look up predefined queries, common stages and examples. For more information, see How to build XQL queries.

[/only]

[only CLOUD-RT]

*   XQL (Build your own queries)

    You can use the Cortex Query Language (XQL) to build complex and flexible queries that search specific datasets or presets, or the entire `xdr_data` dataset. With XQL Search, you create queries based on stages, functions, and operators. To help you build your queries, Cortex Cloud provides tools in the interface that provide suggestions as you type, or you can look up predefined queries, common stages and examples. For more information, see [How to build XQL queries](how-to-build-xql-queries.md).

[/only]

### Note
Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query, and can appear with a slight delay.

### Tip
When creating XQL queries, you can:

- Use the up and down arrow keys to navigate through the auto-suggestion commands and definitions.

[shared B0015 B0016 B0017]

[only CLOUD-PM]

* Predefined queries for different types of entities in **Query** T**emplates.**
* Graph Search to build queries to search assets, findings, and their contextual data. For more information, see [How to build Graph Search queries?](../../reference-and-developer-docs/graph-search/how-to-build-graph-search-queries.md).

[/only]

[only CLOUD-RT]

* Predefined queries for different types of entities
* Graph Search to build queries to search assets, findings, and their contextual data. For more information, see [How to build Graph Search queries?](../../reference-and-developer-docs/graph-search/how-to-build-graph-search-queries.md).

[/only]
