# Supported operators

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Get started with XQL > Supported operators
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/supported-operators
Products: cortex-agentix
Summary: Use supported XQL comparison, Boolean, and set operators in Cortex AgentiX.
Cortex Query Language (XQL) queries support the following comparison, boolean, string, range, and add operators.

### Comparison operators

| Operator | Description |
| --- | --- |
| `=`, `!=` | Equal, Not equal |
| `<`, `<=` | Less than, Less than or equal to |
| `>`, `>=` | Greater than, Greater than or equal to |

### Boolean operators

| Operator | Description |
| --- | --- |
| `and` | Boolean and |
| `or` | Boolean or |
| `not` | Boolean not |
| `intersects` | Returns true if any of the values you want to look for are included in the results of the query. |
| `does not intersect` | Returns true if all of the values you want to look for are not present in the results of the query. |
| `cidr_contains_cidr` | Checks whether one CIDR range is fully contained within another CIDR range. Returns true when every IP address in the inner CIDR range is contained within the outer CIDR range. It returns false otherwise. Both arguments are strings in CIDR notation, such as *10.0.0.0/8*.Syntax: `cidr_contains_cidr(, )`Example: `cidr_contains_cidr("192.168.0.0/16", "192.168.1.0/24")` returns true because 192.168.1.0/24 lies entirely within 192.168.0.0/16. |
|  |  |

### String and range operators

**Operator**
- : Description

**`IN, NOT IN`**
- : Returns true if the integer or string field value is one of the options specified. For example: `action_local_port in(5900,5999)` For string field values, wildcards are supported. In this example a wildcard (`*`) is used to search if the value contains the strings `"word_1"` or `"word_2"` anywhere in the output, or exactly matches the string `"word"`: `str_field in ("*word_1*", "*word_2*", "word")` &gt; **Note:** &gt; In some cases, using an `IN` or `NOT IN` operator combined with a dataset and `filter` stage can be a better alternative to using a `join` stage.

**`CONTAINS, NOT CONTAINS`**
- : Performs a search for an integer or string. Returns true if the speciﬁed string is contained in the ﬁeld. `Contains` and `Not Contains` are also supported within arrays for integers and strings. **Example:** ``` lowercase(actor_process_image_name) contains "psexec" ```

**`~=`**
- : Matches a regular expression. **Example:** ``` action_process_image_name ~= ".*?\.(?:pdf

**`INCIDR, NOT INCIDR`**
- : Performs a search for an IPv4 address or IPv4 range using CIDR notation, and returns true if the address is in range. **Example:** ``` action_remote_ip incidr "192.1.1.1/24" ```It is also possible to define multiple CIDRs with comma separated syntax when building a XQL query in XQL Search or in Correlation Rules. When defining multiple CIDRs, the logical `OR` is used between the CIDRS listed, so as long as one address is in range the entire statement returns `true`. The same logic is used when using the `incidr()` function. For more information on how this logic works to determine whether the `incidr` or `not incidr` operators return `true` or `false`, see `incidr`. **Example:** ``` action_remote_ip incidr "192.168.0.0/24, 1.168.0.0/24" ```Both the IPv4 address and CIDR ranges can be either an explicit string using quotes (`""`), such as `"192.168.0.1"`, or a string field.

**`INCIDR6, NOT INCIDR6`**
- : Performs a search for an IPv6 address or IPv6 range using CIDR notation, and returns true if the address is in range. **Example:** ``` action_remote_ip incidr6 “3031:3233:3435:3637:0000:0000:0000:0000/64” ```It is also possible to define multiple CIDRs with comma separated syntax when building a XQL query in XQL Search or in Correlation Rules. When defining multiple CIDRs, the logical `OR` is used between the CIDRS listed, so as long as one address is in range the entire statement returns `true`. The same logic is used when using the `incidr6()` function. For more information on how this logic works to determine whether the `incidr6` or `not incidr6` operators return `true` or `false`, see `incidr6`. **Example:** ``` action_remote_ip incidr6 "2001:0db8:85a3:0000:0000:8a2e:0000:0000/64, fe80::/10" ```Both the IPv6 address and CIDR ranges can be either an explicit string using quotes (`""`), such as `“3031:3233:3435:3637:0000:0000:0000:0000/64”`, or a string field.

### Add operator for tagging

- Operator: Description
- `add`: **Adding a Single Tag** ``` dataset = xdr_data | tag add "test" ```
- `add`: **Adding a List of Tags** ``` dataset = xdr_data | tag add "test1", "test2", "test3" ```
