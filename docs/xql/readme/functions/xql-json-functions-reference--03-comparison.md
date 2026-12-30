# XQL JSON Functions Reference

Path: Cortex XQL Command Reference > Functions > XQL JSON Functions Reference
Source: https://cortex-docs.paloaltonetworks.com/xql-command-reference-guide/readme/functions/xql-json-functions-reference
Products: cortex-xsiam, cortex-xdr
Part: 3 of 3
## Comparison

**`json_extract()`**
- Returns: String (always)
- Multiple Matches: No
- Search by Key: No
- Strips JSON Quotes: No
- Syntactic Sugar format: `field -> path{}`
- Best For: Extracting any value while preserving JSON formatting

**`json_extract_scalar()`**
- Returns: Plain string (scalar only)
- Multiple Matches: No
- Search by Key: No
- Strips JSON Quotes: Yes
- Syntactic Sugar format: `field -> path`
- Best For: Extracting a single string/number/boolean for filters

**`json_extract_array()`**
- Returns: XQL array (elements doubly-quoted)
- Multiple Matches: No
- Search by Key: No
- Strips JSON Quotes: No
- Syntactic Sugar format: `field -> path[]`
- Best For: Extracting arrays (including arrays of objects)

**`json_extract_scalar_array()`**
- Returns: XQL array of plain strings
- Multiple Matches: No
- Search by Key: No
- Strips JSON Quotes: Yes
- Syntactic Sugar format: No Not supported
- Best For: Extracting arrays of scalar values for comparisons

**`json_path_extract()`**
- Returns: String representation of all matches
- Multiple Matches: Yes
- Search by Key: Yes
- Strips JSON Quotes: No
- Syntactic Sugar format: `field ->-> "$.path"`
- Best For: Recursive search, wildcards, filters, slices, and unions

***

## When to use which function

| Scenario | Recommended Syntax | Reason | Example |
| --- | --- | --- | --- |
| Value at a known, fixed path | `json_extract_scalar()` | Native and far cheaper than the heavy JSONPath engine | `json_extract_scalar(data, "$.user.name")` |
| Key at an unknown depth | `json_path_extract()` | Only function supporting recursive descent (`$..`) | `json_path_extract(data, "$..author")` |
| Same key across all elements of an array | `json_path_extract()` | Wildcard collects every match in a single call | `json_path_extract(data, "$.config[*].author")` |
| Array elements matching a predicate | `json_path_extract()` | Filter expression avoids a follow-up `arrayfilter` | `json_path_extract(data, "$..*[?(@.priority==22.99)])` |
| Last element of an array | `json_path_extract()` | Slice (`[-1:]`) and script (`[(@.length-1)]`) expressions supported | `json_path_extract(data, "$..config[-1:]")` |
| First N elements of an array | `json_path_extract()` | Slice notation `[:N]` is supported | `json_path_extract(data, "$..config[:2]")` |
| A specific set of array indices | `json_path_extract()` | Index union `[0,1]` is supported | `json_path_extract(data, "$..config[0,1]")` |
| Array of complex objects to iterate | `json_extract_array()` | Returns a native array for `arraymap`/`arrayfilter` | `json_extract_array(properties, "$.entities")` |
| Array of simple scalar values | `json_extract_scalar_array()` | Returns clean strings without quotes | `json_extract_scalar_array(user, "$.rolegrants")` |
| Result used in a `filter` equality comparison | `json_extract_scalar()` | `json_path_extract()` output is collection-wrapped and will not match | `filter json_extract_scalar(d, "$.type") = "AUDIT"` |
| Result needed as a native XQL array | `json_path_extract()` + `json_extract_scalar_array()` | `json_path_extract()` returns a string, not a native array | `json_extract_scalar_array(json_path_extract(d, "$..ip"), "$")` |
| Key name contains a dot | `json_extract_scalar()` | `json_path_extract()` cannot address dotted keys at all | `json_extract_scalar(d, "$.['key.name']")` |
| Inside an ingestion rule, streaming rule, or SBAC | `json_extract*()` family | `json_path_extract()` is not available outside search queries | `json_extract_scalar(d, "$.user.name")` |
| Large numeric identifiers (above 2^53) | `json_extract_scalar()` | `json_path_extract()` evaluates numbers as doubles and loses precision | `json_extract_scalar(d, "$.bigid")` |

***

## Known limitations summary

| # | Limitation | Affected Function | Impact | Workaround |
| --- | --- | --- | --- | --- |
| 1 | Very heavy operation | `json_path_extract()` | Significant resource consumption at query time | Use `json_extract_scalar()` when the path is fixed and known |
| 2 | Result is collection-wrapped | `json_path_extract()` | Breaks direct `filter` equality comparisons, even for one match | Chain `json_extract_scalar_array(..., "$")` or `arrayindex()` |
| 3 | Result is a string, not a native XQL array | `json_path_extract()` | `array_contains()` / `arrayexpand` cannot be applied directly | Wrap with `json_extract_array()` or `json_extract_scalar_array()` |
| 4 | No match returns the string `false` | `json_path_extract()` | Not null and not empty, so null-checks report a value as present | Compare explicitly against `"false"` |
| 5 | Field names are case-sensitive | All JSON functions | A case mismatch returns `false` instead of raising an error | Match the JSON structure exactly |
| 6 | Keys containing a dot are unreachable | `json_path_extract()` | `$.['key.name']` is read as `key` → `name`, and returns `false` | Rename the key at ingestion; no path syntax can address it |
| 7 | Bracket notation is a recursive descent | `json_path_extract()` | `$.['UserName']` also matches nested keys, not just the root child | Use an explicit dot path when a direct child is intended |
| 8 | Path must start with `$.` | `json_path_extract()` | `$['key']`, `$[0]` and bare `$` fail with a validation error | Always prefix the path with `$.` |
| 9 | Negative slice step never matches | `json_path_extract()` | `[::-1]` returns `false` rather than reversing the array | Use `[-1:]`, or reverse after extraction |
| 10 | Integers lose precision above 2^53 | `json_path_extract()` | `9007199254740993` is returned as `9007199254740992` | Extract large IDs as strings |
| 11 | JSONPath must be a literal string | `json_path_extract()` | The path cannot be built from a field or expression at query time | Hard-code the path, or branch with `if()` |
| 12 | Search queries only | `json_path_extract()` | Unavailable in ingestion (XIF), streaming, and dataset SBAC | Use `json_extract*()` functions in those contexts |
| 13 | Requires a valid JSON-formatted string input | All JSON functions | A bad literal fails at compile time; a bad column value gives null | Wrap the input with `to_json_string()` |
| 14 | Wildcard on an object nests matched arrays | `json_path_extract()` | `$.Firewall.*` yields a doubly-nested `[[...],{...}]` structure | Target the array directly, or post-process the nested result |

***

## JSONPath Quick Reference

| Expression | Description | `json_path_extract()` | `json_extract*()` |
| --- | --- | --- | --- |
| `$` | Root element (alone, not a valid path, see `$.` rule) | No | Yes |
| `$.key` | Child element named `key` | Yes | Yes |
| `$.a.b` | Nested child: `b` inside `a` | Yes | Yes |
| `$.array[0]` | First element of an array | Yes | Yes |
| `$.array[*]` | All elements of an array | Yes | Partial |
| `$.object.*` | All direct properties of an object | Yes | No |
| `$..key` | Recursive descent, `key` at any depth | Yes | No |
| `$.a..key` | Recursive descent scoped beneath `a` | Yes | No |
| `$..*[?(@.k==v)]` | Filter expression on matching elements | Yes | No |
| `$.array[(@.length-1)]` | Script expression, last element by computed index | Yes | No |
| `$.array[-1:]` | Slice from the end of an array | Yes | No |
| `$.array[:2]` | Slice from the beginning of an array | Yes | No |
| `$.array[::2]` | Slice with a positive step | Yes | No |
| `$.array[::-1]` | Slice with a negative step, **never matches** | No | No |
| `$.array[0,1]` | Union of specific array indices | Yes | No |
| `$.['key']` | Bracket notation, behaves as a **recursive descent** | Yes | Yes |
| `$.['key.name']` | Bracket notation for a key containing a **dot** | No | Yes |
| `$['key']` | Bracket notation without the leading `$.` | No | Yes |
| `$[@field]` | Root-level bracket notation for keys starting with `@` | No | Yes |

***

## Related Articles

* **Stages:** `alter`
* **Functions:** `json_extract`, `json_extract_array`, `json_extract_scalar`, `json_extract_scalar_array`, `to_json_string`
