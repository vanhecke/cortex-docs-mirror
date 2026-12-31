# parse_json
> Use `parse_json` in Cortex Parsing Rules.
Applies to: XSIAM XDR
Topics: parsing-and-mapping
src: cortex-xsiam/configure-cortex-xsiam/data-management/parsing-rules/parsing-rules-file-structure-and-syntax/ingest/parse_json, cortex-xdr/configure-cortex-xdr/data-management/parsing-rules/parsing-rules-file-structure-and-syntax/ingest/parse_json

### Syntax

[only XSIAM]

```sql
parse_json(<string>)
```

[/only]

[only XDR]

```
parse_json()
```

[/only]

### Description

[only XSIAM]

The `parse_json()` function processes a JSON string and returns an object whose structure is determined by the input string.

[/only]

[only XDR]

The `parse_json()` function processes a JSON string and returns an object whose structure (key and\
value pairs) is determined by the input parameters.

[/only]
