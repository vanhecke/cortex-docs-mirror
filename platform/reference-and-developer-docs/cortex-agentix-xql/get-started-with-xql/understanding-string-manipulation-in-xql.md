# Understanding string manipulation in XQL
> Learn how to manipulate strings in XQL using double and triple quotes in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/understanding-string-manipulation-in-xql, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/understanding-string-manipulation-in-xql, cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/understanding-string-manipulation-in-xql, cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/understanding-string-manipulation-in-xql, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/understanding-string-manipulation-in-xql

When you define string values in Cortex Query Language (XQL) queries, it's important to understand how XQL interprets the text between the quotes, so that your queries return the results you expect.

[only XSIAM XDR AGENTIX]

Cortex enables you to define string values with single double quotes (`"<text>"`) or triple double quotes (`"""<text>"""`). You can use either form in stages, functions, and operators, with or without wildcards. The two forms differ only in how they handle backslash escape sequences. String values are most commonly defined in the `alter` and `filter` stages, so the following examples use these stages.

[/only]

[only CLOUD-PM CLOUD-RT]

Cortex enables you to define string values with single double quotes (`"<text>"`) or triple double quotes (`"""<text>"""`). You can use either form in stages, functions, and operators, with or without wildcards. The two forms differ only in how they handle backslash escape sequences. String values are most commonly defined in the `alter` and `filter` stages, so the examples below use these stages.

[/only]

The quote style doesn't determine whether a string is treated as a regular expression. Regular expression matching is done by specific operators and functions, such as `~=` and `regextract`. XQL uses [RE2](https://github.com/google/re2/wiki/Syntax) for its regular expression implementation.

**Using single double quotes**

Single double quotes (`"<text>"`) include the following functionality:

[only XSIAM XDR AGENTIX]

* Escape sequences, such as `\n` (new line) or `\t` (tab), aren't processed. A backslash is treated as a plain character. The only exception is `\"`, which produces a literal double quote.
* When the string is used in a comparison, such as in a `filter` stage, asterisks (\*) are processed as XQL wildcards and match any sequence of characters.

**Warning:**
Don't end a string in single double quotes with a backslash. A backslash followed by the closing quote (`\"`) is read as an escaped quote, so the string doesn't end where you expect.

[/only]

[only CLOUD-PM CLOUD-RT]

* Escape sequences, such as `\n` (new line) or `\t` (tab), aren't processed. A backslash is treated as a plain character.
* Wildcards using the asterisk (\*) are processed as XQL wildcards and match any sequence of characters.

[/only]

Example

[only XSIAM XDR AGENTIX]

`"C:\temp\logs"` means to look for `C:\temp\logs`

[/only]

[only CLOUD-PM CLOUD-RT]

`"\test\"` means to look for `\test\`

[/only]

**Using triple double quotes**

Triple double quotes (`"""<text>"""`) include the following functionality:

[only XSIAM XDR AGENTIX]

* Escape sequences are processed. The supported escape sequences are `\\` (backslash), `\"` (double quote), `\n` (new line), `\r` (carriage return), `\t` (tab), `\b` (backspace), and `\f` (form feed). To include a literal backslash, escape it as `\\`.
* Any other backslash sequence, such as `\d` in a regular expression, causes a syntax error. A double quote inside the string must be escaped as `\"`.
* When the string is used in a comparison, such as in a `filter` stage, asterisks (\*) are processed as XQL wildcards and match any sequence of characters.

[/only]

[only CLOUD-PM CLOUD-RT]

* Escape sequences, such as `\n` (new line) or `\t` (tab), are processed. To include a literal backslash, escape it as `\\`.
* Wildcards using the asterisk (\*) are processed as XQL wildcards and match any sequence of characters.

[/only]

Example

[only XSIAM XDR AGENTIX]

`"""C:\\temp\\logs"""` means to look for `C:\temp\logs`

[/only]

[only CLOUD-PM CLOUD-RT]

`"""\\test\\"""` means to look for `\test\`

[/only]

**Understanding the results**:

[only XSIAM XDR AGENTIX]

* Each double backslash (`\\`) becomes a single backslash (`\`), because it's processed as an escaped backslash.
* `C:`, `temp`, and `logs` are interpreted as literal.

[/only]

[only CLOUD-PM CLOUD-RT]

* The double backslashes (`\\`) at the beginning become a single backslash (`\`), because they're processed as an escaped backslash.
* `test` is interpreted as literal.
* The double backslashes (`\\`) at the end become a single backslash (`\`), because they're processed as an escaped backslash.

[/only]

**Wildcard examples**

When you compare a field to a string that contains wildcards, the pattern must match the entire field value, so the position of the asterisk (\*) matters. Wildcards behave the same way in single and triple double quotes.

The following table shows how different patterns compare to the field value `adam.testadam`, for example in `filter test = "*test*"`.

| Pattern | Matches values that | Matches `adam.testadam` |
|---|---|---|
| `"test*"` | Begin with `test` | No |
| `"*test"` | End with `test` | No |
| `"*test*"` | Contain `test`, with any characters before and after it | Yes |

**Query example using alter**

When using the `alter` stage, you can use both single (`"<text>"`) and triple (`"""<text>"""`) double quotes when specifying string values. The difference lies in how escape sequences are interpreted.

Example

[only XSIAM XDR AGENTIX]

```sql
config timeframe = 10y
| dataset = test_dataset
| limit 1
| alter test = "C:\temp\logs"
| alter test_triple = """C:\temp\\logs"""
| fields test, test_triple
```

[/only]

[only CLOUD-PM CLOUD-RT]

```sql
config timeframe = 10y 
| dataset = test_dataset  
| limit 1
| alter test = "\test\"
| alter test_triple = """\\\test\\"""
| fields test, test_triple
```

[/only]

**Understanding the query and results**

[only XSIAM XDR AGENTIX]

* `test` field using single double quotes:
  * The string is defined as `"C:\temp\logs"`.
  * The output results display `C:\temp\logs` exactly as written, because no escape sequences are processed.
* `test_triple` field using triple double quotes:
  * The string is defined as `"""C:\temp\\logs"""`.
  * The output results display `C: emp\logs` (with a tab between `C:` and the text `emp`) because:
    * `C:`: Interpreted as literal.
    * `\t`: Interpreted as a tab.
    * `emp`: Interpreted as literal.
    * `\\`: The two backslashes become a single backslash `\`.
    * `logs`: Interpreted as literal.

To get the same output as the `test` field with triple double quotes, define the string as `"""C:\\temp\\logs"""`.

[/only]

[only CLOUD-PM CLOUD-RT]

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

[/only]

**Query example using filter**

When using the `filter` stage, you can use both single (`"<text>"`) and triple (`"""<text>"""`) double quotes when specifying string values. The difference lies in how escape sequences are interpreted.

The examples provided are based on the following data table for a dataset called `test_dataset`. In the `TEST` column, `\t` is a literal backslash followed by the letter `t`, and the space in `12 3` and `12 35897` is a tab character.

| TIME | TEST |
|---|---|
| Mar 26th 2022 19:26:07 | 12\t3 |
| May 7th 2023 15:16:00 | 12 3 |
| Jun 8th 2024 16:56:27 | 1233 |
| Mar 26th 2024 19:26:07 | 123 |
| Apr 5th 2024 11:21:02 | 12\t34563 |
| Apr 9th 2025 13:22:22 | 1233345 |
| May 9th 2025 13:22:22 | 12 35897 |
| May 30th 2025 21:45:02 | 116 |

```sql
config timeframe = 10y
| dataset = test_dataset
| filter test = "12\t3*"
| fields test
```

**Output results table**:

| TIME | TEST |
|---|---|
| Mar 26th 2022 19:26:07 | 12\t3 |
| Apr 5th 2024 11:21:02 | 12\t34563 |

**Explanation of results**:

The `\t` in `"12\t3*"` isn't processed as an escape sequence, so it matches a literal backslash followed by the letter `t`. The asterisk (`*`) is processed as an XQL wildcard, so the filter matches any value that begins with `12\t3`.

```sql
config timeframe = 10y
| dataset = test_dataset
| filter test = """12\t3*"""
| fields test
```

**Output results table**:

| TIME | TEST |
|---|---|
| May 7th 2023 15:16:00 | 12 3 |
| May 9th 2025 13:22:22 | 12 35897 |

**Explanation of results**:

The `\t` in `"""12\t3*"""` is processed as a tab escape character. The asterisk (`*`) is processed as an XQL wildcard, so the filter matches any value that begins with `12<tab>3`.
