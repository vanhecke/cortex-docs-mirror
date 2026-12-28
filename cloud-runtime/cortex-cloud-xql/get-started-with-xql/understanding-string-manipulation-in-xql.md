---
description: >-
  Learn more about string manipulation in Cortex Query Language (XQL) using
  double and triple quotes.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Understanding string manipulation in XQL

When you define string values in Cortex Query Language (XQL) queries, it's important to understand how XQL interprets the text between the quotes, so that your queries return the results you expect.

Cortex Cloud enables you to define string values with single double quotes (`"<text>"`) or triple double quotes (`"""<text>"""`). You can use either form in stages, functions, and operators, with or without wildcards. The two forms differ only in how they handle backslash escape sequences. String values are most commonly defined in the `alter` and `filter` stages, so the examples below use these stages.

The quote style doesn't determine whether a string is treated as a regular expression. Regular expression matching is done by specific operators and functions, such as `~=` and `regextract`. XQL uses [RE2](https://github.com/google/re2/wiki/Syntax) for its regular expression implementation.

<details>

<summary>Using single double quotes</summary>

Single double quotes (`"<text>"`) include the following functionality:

* Escape sequences, such as `\n` (new line) or `\t` (tab), aren't processed. A backslash is treated as a plain character.
* Wildcards using the asterisk (\*) are processed as XQL wildcards and match any sequence of characters.

Example

`"\test\"` means to look for `\test\`

</details>

<details>

<summary>Using triple double quotes</summary>

Triple double quotes (`"""<text>"""`) include the following functionality:

* Escape sequences, such as `\n` (new line) or `\t` (tab), are processed. To include a literal backslash, escape it as `\\`.
* Wildcards using the asterisk (\*) are processed as XQL wildcards and match any sequence of characters.

Example

`"""\\test\\"""` means to look for `\test\`

**Understanding the results**:

* The double backslashes (`\\`) at the beginning become a single backslash (`\`), because they're processed as an escaped backslash.
* `test` is interpreted as literal.
* The double backslashes (`\\`) at the end become a single backslash (`\`), because they're processed as an escaped backslash.

</details>

<details>

<summary>Wildcard examples</summary>

When you compare a field to a string that contains wildcards, the pattern must match the entire field value, so the position of the asterisk (\*) matters. Wildcards behave the same way in single and triple double quotes.

The following table shows how different patterns compare to the field value `adam.testadam`, for example in `filter test = "*test*"`.

| Pattern    | Matches values that                                     | Matches `adam.testadam` |
| ---------- | ------------------------------------------------------- | ----------------------- |
| `"test*"`  | Begin with `test`                                       | No                      |
| `"*test"`  | End with `test`                                         | No                      |
| `"*test*"` | Contain `test`, with any characters before and after it | Yes                     |

</details>

<details>

<summary>Query example using alter</summary>

When using the `alter` stage, you can use both single (`"<text>"`) and triple (`"""<text>"""`) double quotes when specifying string values. The difference lies in how escape sequences are interpreted.

Example

```sql
config timeframe = 10y 
| dataset = test_dataset  
| limit 1
| alter test = "\test\"
| alter test_triple = """\\\test\\"""
| fields test, test_triple
```

**Understanding the query and results**

* `test` field using single double quotes:
  * The string is defined as `"\test\"`.
  * The output results display `\test\` exactly as written, because no escape sequences are processed.
* `test_triple` field using triple double quotes:
  * The string is defined as `"""\\\test\\"""`.
  * The output results display `\ est\` (with a tab between `\` and the text `est`) because:
    * `\\`: The first two backslashes become a single backslash `\`.
    * `\t`: Interpreted as a tab.
    * `est`: Interpreted as literal.
    * `\\`: The last two backslashes become a single backslash `\`.

To get the same output as the `test` field with triple double quotes, define the string as `"""\\test\\"""`.

</details>

<details>

<summary>Query example using filter</summary>

When using the `filter` stage, you can use both single (`"<text>"`) and triple (`"""<text>"""`) double quotes when specifying string values. The difference lies in how escape sequences are interpreted.

The examples provided are based on the following data table for a dataset called `test_dataset`. In the `TEST` column, `\t` is a literal backslash followed by the letter `t`, and the space in `12 3` and `12 35897` is a tab character.

| TIME                   | TEST      |
| ---------------------- | --------- |
| Mar 26th 2022 19:26:07 | 12\t3     |
| May 7th 2023 15:16:00  | 12 3      |
| Jun 8th 2024 16:56:27  | 1233      |
| Mar 26th 2024 19:26:07 | 123       |
| Apr 5th 2024 11:21:02  | 12\t34563 |
| Apr 9th 2025 13:22:22  | 1233345   |
| May 9th 2025 13:22:22  | 12 35897  |
| May 30th 2025 21:45:02 | 116       |

```sql
config timeframe = 10y 
| dataset = test_dataset  
| filter test = "12\t3*"
| fields test
```

**Output results table**:

| TIME                   | TEST      |
| ---------------------- | --------- |
| Mar 26th 2022 19:26:07 | 12\t3     |
| Apr 5th 2024 11:21:02  | 12\t34563 |

**Explanation of results**:

The `\t` in `"12\t3*"` isn't processed as an escape sequence, so it matches a literal backslash followed by the letter `t`. The asterisk (`*`) is processed as an XQL wildcard, so the filter matches any value that begins with `12\t3`.

```sql
config timeframe = 10y 
| dataset = test_dataset  
| filter test = """12\t3*"""
| fields test
```

**Output results table**:

| TIME                  | TEST     |
| --------------------- | -------- |
| May 7th 2023 15:16:00 | 12 3     |
| May 9th 2025 13:22:22 | 12 35897 |

**Explanation of results**:

The `\t` in `"""12\t3*"""` is processed as a tab escape character. The asterisk (`*`) is processed as an XQL wildcard, so the filter matches any value that begins with `12<tab>3`.

</details>
