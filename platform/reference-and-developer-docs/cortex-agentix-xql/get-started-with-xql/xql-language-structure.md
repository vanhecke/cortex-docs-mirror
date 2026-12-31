# XQL Language Structure
> Understand Cortex Query Language query structure in Cortex AgentiX.
Applies to: AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../cortex-xdr-xql/get-started-with-xql/xql-language-structure.md`; XSIAM `xql-language-structure~xsiam.md`
src: cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/xql-language-structure

Cortex Query Language (XQL) queries usually begin by defining a data source, either a dataset or the Cortex Data Model (XDM). In an XDM query, you must specify the dataset mapped to the XDM that you want to query. In a dataset query, unless otherwise specified, the query runs against the default dataset, `xdr_data`. You can change the default dataset on the **Dataset Management** page. For more information, see [What are datasets?](../../../configure-cortex-xsiam/data-management/dataset-management/what-are-datasets.md).

After specifying a data source, you use zero or more stages to form the XQL query. Each stage is delimited using a pipe character (`|`). The function performed by each stage is identified by the stage keyword that you provide. XQL queries can contain different components depending on the type of query you want to build.
