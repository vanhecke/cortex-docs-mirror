---
description: >-
  Learn more about how Cortex XDR treats JSON functions in the Cortex Query
  Language.
tags:
  - cortex-xdr
---

# JSON functions

The Cortex Query Language (XQL) includes the following JSON functions:

* [`json_extract`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/json_extract)
* [`json_extract_scalar`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/json_extract_scalar)
* [`json_extract_array`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/json_extract_array)
* [`json_extract_scalar_array`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/json_extract_scalar_array)
* [`json_path_extract`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/json_path_extract)
* [`to_json_string`](https://app.gitbook.com/s/fUtoMSNyY2P8jbK3cQsM/readme/functions/to_json_string)

Before using any of these functions, it's important to understand how Cortex XDR treats JSON so you can accurately formulate your queries using the correct syntax.

{% hint style="info" %}
### Important

JSON field names are case sensitive, so the key to field pairing must be identical in an XQL query for results to be found. For example, if a field name is `"TIMESTAMP"` and your query looks for `"timestamp"`, no results are found.
{% endhint %}

<details>

<summary>&#x3C;json_path></summary>

Each JSON function includes defining a `<json_path>` in both the regular syntax and when using the syntactic sugar format. The `<json_path>` argument identifies the data of the JSON object you want to extract using dot-notation. When using the regular syntax, the beginning of the object is represented by a `$`. This `$` is not required when using the syntactic sugar format.

Example

If you have the following object:

```json
{
  "a_field" : "This is a_field value",
  "b_field" : {
                 "c_field" : "This is c_field value"
              }
}
```

Then the path using the regular syntax:

```sql
$.a_field
```

Returns `"This is a_field value"`. The following path returns `"This is c_field value"`:

```sql
$.b_field.c_field
```

</details>

<details>

<summary>Field in &#x3C;json_path> contains characters</summary>

#### In the regular syntax

When using the regular syntax to write your XQL queries and a field in the `<json_path>` contains characters, such as a dot (.) or colon (:), the syntax needs to be tweaked slightly to account for the `<json_field>`.

For example, when using the `json_extract` function, the previous regular syntax would need to be changed to an updated syntax to account for the field in the `<json_path>` containing characters.

Previous regular syntax for the `json_extract` function:

```sql
json_extract(<json_object_formatted_string>, <json_path>)
```

Updated regular syntax for the `json_extract` function, where the `<json_field>` now includes single quotation marks as `'<json_field>'`:

```sql
json_extract(<json_object_formatted_string>, "['<json_field>']")
```

For each JSON function, the regular syntax can change slightly, but the `"['<json_field>']"` format is the same. The `"['<json_field>']"` identifies the data you want to extract using bracket notation, where the data extracted is dependent on your syntax.

Example

If you have the following JSON object defined:

```json
{"a.b": 
    {"inn": 
        {"one":1}
    }
}
```

To extract the data `{"one":1}`, the `"['<json_field>']"` would need to be defined as `"$['a.b'].inn"` for all JSON functions. For example, when using the `json_extract` function, the regular syntax is:

```sql
json_extract(json_data, "$['a.b'].inn")
```

To extract the data `{"inn": {"one":1}}`, the `"['<json_field>']"` would need to be defined as `"$['a.b']"` for all JSON functions. For example, when using the `json_extract` function, the regular syntax is:

```sql
json_extract(json_data, "$['a.b']")
```

Example

If you have the following JSON object defined:

```json
{"a.b": 
    {"inn.inn": 
        {"one":1}
    }
}
```

To extract the data `{"one":1}`, the `"['<json_field>']"` would need to be defined as `"$['a.b']['inn.inn']"` for all JSON functions. For example, when using the `json_extract` function, the regular syntax is:

```sql
json_extract(json_data, "$['a.b']['inn.inn']")
```

#### In the syntactic sugar format

To make it easier for you to write your XQL queries, each JSON function includes an optional syntactic sugar format as opposed to using the regular syntax. When defining the syntactic sugar format and a field in the `<json_path>` contains characters, such as a dot (.) or colon (:), the syntax needs to be tweaked slightly to account for the `<json_field>`.

For example, when using the `json_extract` function, the previous syntactic sugar format would need to be changed to an updated syntax to account for the field in the `<json_path>` containing characters.

Previous syntactic sugar format for the `json_extract` function:

```sql
<json_object_formatted_string> -> <json_path>{}
```

Updated syntactic sugar format for the `json_extract` function, where the `<json_field>` now includes quotations as `"<json_field>"`:

```sql
<json_object_formatted_string> -> ["<json_field>"]{}
```

For each JSON function, the syntax of the syntactic sugar format can change slightly, but the `["<json_field>"]` format is the same. The `["<json_field>"]` identifies the data you want to extract using bracket notation, where the data extracted is dependent on your syntax.

Example

If you have the following JSON object defined:

```json
{"a.b": 
    {"inn": 
        {"one":1}
    }
}
```

To extract the data `{"one":1}`, the `["<json_field>"]` would need to be defined as `["a.b"].inn` for all JSON functions. For example, when using the `json_extract` function, the syntactic sugar format is:

```sql
json_data -> ["a.b"].inn{}
```

To extract the data `{"inn": {"one":1}}`, the `["<json_field>"]` would need to be defined as `["a.b"]` for all JSON functions. For example, when using the `json_extract` function, the syntactic sugar format is:

```sql
json_data -> ["a.b"]{}
```

Example

If you have the following `json_object` defined:

```json
{"a.b": 
    {"inn.inn": 
        {"one":1}
    }
}
```

To extract the data `{"one":1}`, the `["<json_field>"]` would need to be defined as `["a.b"]["inn.inn"]` for all JSON functions. For example, when using the `json_extract` function, the syntactic sugar format is:

```sql
json_data -> ["a.b"]["inn.inn"]{}
```

</details>
