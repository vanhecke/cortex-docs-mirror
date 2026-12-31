# Datasets and presets
> Learn about XQL built-in datasets, custom datasets, and presets in Cortex.
Applies to: XSIAM XDR
Other versions: CLOUD-PM CLOUD-RT `../../../cortex-cloud-xql/get-started-with-xql/datasets-and-presets.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/datasets-and-presets

Every Cortex Query Language (XQL) dataset query begins by identifying a data source that the query will run against. Each data source has a unique name, and a series of fields. Your query specifies the data source, and then provides stages that identify fields of interest and perform operations against those fields.

You can query against either datasets or presets in a dataset query. XQL supports using different languages for dataset and field names. In addition, the dataset formats supported are dependent on the data retention offerings available in Cortex according to whether you want to query hot storage (default) or cold storage. For more information, see [XQL Language Structure](xql-language-structure~xsiam.md).

## Presets

Presets provide predefined collections of `xdr_data` fields organized for specific use cases, such as authentication, network traffic, or file operations. Presets act as predefined views or "stories" (for example, `authentication_story` and `network_story`) that combine disparate events and logs into a common, easy-to-read schema.

Use the `preset` keyword to specify a preset in your query.

### Preset optimization principles

While presets offer convenience by pre-grouping fields, they are designed to provide "well-decorated" results rather than prioritized performance.

* **Performance vs. convenience**: For specific use cases where performance is the priority, it is often better to query `| dataset = xdr_data` directly with explicit filters (such as `filter event_type = ...`).
* **Best practices**: To optimize any query, always apply `filter` stages as early as possible and use the `fields` stage to select only the necessary columns.
* **Sorting**: Presets are sorted at random by the first one million results found.

### Story presets

Story presets stitch together agent events and log files into a common schema. You can choose between standard and performance-optimized versions:

* **`authentication_story` and `network_story`**: Standard presets that include a de-duplication process to ensure unique results.
* **`authentication_story_v2` and `network_story_v2`**: New versions designed for a major performance boost while preserving the exact same data structure.

**Warning:**
**Important**

The V2 presets achieve faster processing times by avoiding the de-duplication process. Consequently, some queries may return more rows (representing older versions of a story) compared to the standard presets. You can choose the preset version that best fits your needs, whether you prioritize de-duplicated data or raw processing speed.

### System presets

| Preset | Contains | Notes |
|---|---|---|
| `data_ingestion_metrics` | Data ingestion health metrics | This preset will be deprecated in the next release and replaced by `metrics_view`. |
| `metrics_view` | Data ingestion health metrics | |
| `device_control` | USB device connect and disconnect events reported by the agent | Also available in the `xdr_data` dataset. See [xdr\_data and its subsets](datasets-and-presets/xdr-data-and-its-subsets.md). |
| `host_inventory` | Host Inventory and Vulnerability Assessment | |

The following Host Inventory presets are also available:

* `host_inventory_accessibility`
* `host_inventory_applications`
* `host_inventory_auto_runs`
* `host_inventory_cpus`
* `host_inventory_daemons`
* `host_inventory_disks`
* `host_inventory_drivers`
* `host_inventory_endpoints`
* `host_inventory_extensions`
* `host_inventory_groups`
* `host_inventory_kbs`
* `host_inventory_mounts`
* `host_inventory_services`
* `host_inventory_shares`
* `host_inventory_users`
* `host_inventory_volumes`
* `host_inventory_vss`

## Datasets

[only XSIAM]

The standard, built-in data source that is available in every Cortex XSIAM instance is the `xdr_data` dataset. This is a very large dataset with many available fields. For more information about this dataset, see [Cortex XQL Schema Reference Guide](../../../readme~k8s.md).

This dataset is comprised of both raw Endpoint Detection and Response (EDR) events reported by the Cortex XSIAM agent, and of logs from different sources such as third-party logs. To help you investigate events more efficiently, Cortex XSIAM also stitches these logs and events together into common schemas called stories. These stories are available using the Cortex XSIAM presets.

[/only]

[only XDR]

The standard, built-in data source that is available in every Cortex XDR instance is the `xdr_data` dataset. This is a very large dataset with many available fields. For more information about this dataset, see [Cortex XQL Schema Reference](../../../readme~k8s.md).

This dataset is comprised of both raw Endpoint Detection and Response (EDR) events reported by the Cortex XDR agent, and of logs from different sources such as third-party logs. To help you investigate events more efficiently, Cortex XDR also stitches these logs and events together into common schemas called stories. These stories are available using the Cortex XDR presets.

[/only]

### Building queries in XQL

When building queries in XQL, keep the following in mind about datasets:

[only XSIAM]

* Use the `dataset` keyword to specify a dataset on your query.
* Create custom datasets using the [target](../../../../reference/xql/readme/stages/target.md) stage.
* Dataset names can use uppercase characters, but in queries, dataset names are always treated as if they are lowercase. In addition, dataset names are supported using different languages, numbers (**`0-9`**), and underscores (**`_`**). However, underscores cannot be the first character.
* Upon ingestion, all fields are retained, even fields with a null value. You can also use XQL to query parsing rules for null values.
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type the XQL query in real time and can appear with a slight delay.

[/only]

[only XDR]

* Use the `dataset` keyword to specify a dataset on your query.
* Create custom datasets using the [target](../../../../reference/xql/readme/stages/target.md) stage.
* Dataset names can use uppercase characters, but in queries dataset names are always treated as if they are lowercase. In addition, dataset names are supported using different languages, numbers (**`0-9`**), and underscores (**`_`**). Yet, underscores cannot be the first character of the name.
* Upon ingestion, all fields are retained even fields with a null value. You can also use XQL to query parsing rules for null values.
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

[/only]

### Available datasets

The datasets available for queries depend on your integrations. Datasets are grouped on the following pages:

[only XSIAM]

* [System datasets](datasets-and-presets/system-datasets.md): Datasets that Cortex XSIAM generates about its own cases, issues, playbooks, rules, metrics, and health.
* [xdr\_data and its subsets](datasets-and-presets/xdr-data-and-its-subsets.md): The default dataset, the sources that write to it, and the datasets that contain a subset of its fields.
* [Integration datasets](datasets-and-presets/integration-datasets.md): Fixed dataset names for specific third-party and Palo Alto Networks integrations.
* [Datasets named by vendor and product](datasets-and-presets/datasets-named-by-vendor-and-product.md): Sources that write to a dataset named in the format `<Vendor>_<Product>_raw`.
* [Forensics datasets](datasets-and-presets/forensics-datasets.md): Datasets from Windows endpoints using the Cortex XSIAM Forensics add-on.

[/only]

[only XDR]

* [System datasets](datasets-and-presets/system-datasets.md): Datasets that Cortex XDR generates about its own cases, issues, playbooks, rules, metrics, and health.
* [xdr\_data and its subsets](datasets-and-presets/xdr-data-and-its-subsets.md): The default dataset, the sources that write to it, and the datasets that contain a subset of its fields.
* [Integration datasets](datasets-and-presets/integration-datasets.md): Fixed dataset names for specific third-party and Palo Alto Networks integrations.
* [Datasets named by vendor and product](datasets-and-presets/datasets-named-by-vendor-and-product.md): Sources that write to a dataset named in the format `<Vendor>_<Product>_raw`.
* [Forensics datasets](datasets-and-presets/forensics-datasets.md): Datasets from Windows endpoints using the Cortex XDR Forensics Add-on.

[/only]
