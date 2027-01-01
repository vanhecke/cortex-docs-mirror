# Parsing Rules Raw Dataset
> Work with the raw dataset used by Cortex Parsing Rules.
Applies to: XSIAM XDR
Topics: parsing-and-mapping
src: cortex-xsiam/configure-cortex-xsiam/data-management/parsing-rules/parsing-rules-raw-dataset, cortex-xdr/configure-cortex-xdr/data-management/parsing-rules/parsing-rules-raw-dataset

[only XDR]

**Note:**
### License

Requires a Data Collection add-on.

[/only]

**Warning:**
### Prerequisite

[shared B0035]

Each vendor and product has its own raw dataset that uses the format `<vendor>_<product>_raw`. For example, for Palo Alto Networks Next-Generation Firewall, the dataset is called `panw_ngfw_raw`. This raw dataset by default keeps all raw logs, whether ingested or dropped for other datasets.

You can override the default raw dataset, by creating an `INGEST` section referring to that dataset.

[only XDR]

Example

[/only]

The following syntax overrides the `panw_ngfw_raw` automatic Parsing Rule:

[only XSIAM]

```sql
[ingest:vendor=panw, product=ngfw, target_dataset=panw_ngfw_raw]
filter ... | alter ...;
```

[/only]

[only XDR]

```programlisting
[ingest:vendor=panw, product=ngfw, target_dataset=panw_ngfw_raw]
filter ... | alter ...;
```

[/only]
