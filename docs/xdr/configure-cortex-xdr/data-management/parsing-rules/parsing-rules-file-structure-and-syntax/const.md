# CONST

Path: Cortex XDR Documentation > Configure Cortex XDR > Data management > Parsing Rules > Parsing Rules file structure and syntax > CONST
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/data-management/parsing-rules/parsing-rules-file-structure-and-syntax/const
Products: cortex-xdr
Summary: Use the CONST command to define constant values.
> **Note:** ### License
>
> **Note:** Requires a Data Collection add-on.

> **Warning:** ### Prerequisite
>
> **Warning:** Parsing Rules requires **View/Edit** RBAC permissions for **Data Management** (under **Configurations** → **Data Management**), which are the same permissions required for Dataset Management, Data Model Rules, and Event Forwarding.

A `CONST` section is used to define strings and numbers that can be reused multiple times within Cortex Query Language (XQL) statements in other `INGEST` sections by using `$constName`. This can be helpful to avoid writing the same value in multiple sections, similar to constants in modern programming languages.

Example

```programlisting
[CONST]
DEFAULT_DEVICE_NAME = "firewall3060";       // string
FILE_REGEX = "c:\\users\\[a-zA-Z0-9.]*";    // complex string
my_num = 3;                                 /* int */
```

An example of using a `CONST` inside XQL statements in other `INGEST` sections using `$constName`:

> **Note:** ### Note
>
> **Note:** The dollar sign (`$`) must be adjacent to the `[CONST]` name, without any whitespace in between.

```programlisting
...
| filter device_name = $DEFAULT_DEVICE_NAME
| alter new_field = JSON_EXTRACT(field, $FILE_REGEX)
| filter age < $MAX_TIMEOUT
| join type=$DEFAULT_JOIN_TYPE conflict_strategy=$DEFAULT_JOIN_CONFLICT_STRATEGY (dataset=my_lookup) as inn url=inn.url
...
```

> **Note:** ### Important
>
> **Note:** Only quoted or integer terminal values are considered valid for `CONST` sections.

Example

These will not compile:

```programlisting
[CONST]
WORD_CONST = abcde;                             //invalid
func_val = regex_extract(_raw_log, "regex");    // not possible
RECURSIVE_CONST = $WORD_CONST;                  // not terminal - not possible
```

`CONST` sections are meant to replace values. Other types, such as column names, are not supported:

```programlisting
...
| filter $DEVICE_NAME = "my_device"             // illegal
...
```

A few more points to keep in mind when writing `CONST` sections:

* `CONST` names are not case-sensitive. They can be written in any user-desired casing, such as UPPER_SNAKE, lower_snake, camelCase, and CamelCase. For example, `MY_CONST=My_Const=my_const`.
* `CONST` names must be unique inside a section, and across all sections of the file. You cannot have the same `CONST` name defined again in the same section, or in any other `CONST` sections in the file.
* Since section order is unimportant, you do not have to declare a `CONST` before using it. You can have the `CONST` section written below other sections that use those `CONST` sections.
* A `CONST` is an add-on to the Parsing Rule syntax and is optional to configure.
* `CONST` syntax is derived from XQL, but includes the modifications explained in [Parsing Rules file structure and syntax]().
