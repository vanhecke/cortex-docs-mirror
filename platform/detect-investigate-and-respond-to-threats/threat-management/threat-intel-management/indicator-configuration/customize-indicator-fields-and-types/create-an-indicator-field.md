# Create an indicator field
> Create custom fields to store additional threat indicator information.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/customize-indicator-fields-and-types/create-an-indicator-field, cortex-agentix/detect-investigate-and-respond-to-threats/threat-intel-management/indicator-configuration/customize-indicator-fields-and-types/create-an-indicator-field

**Create an indicator field**

Indicator fields are used to add specific indicator information to issues. When you create an indicator field, you can associate the field to a specific indicator type or all indicator types.

**Note:**
Cortex IOC fields are based on the STIX 2.1 specifications. For more information, see [Indicator field structure](create-an-indicator-field/indicator-field-structure.md).

**Field types**

| Field type | Description |
|---|---|
| Boolean | Checkbox |
| Date picker | Adds the date to the field. |
| Grid (table) | Include an interactive, editable grid as a field type for selected indicator types or all indicator types.
When you select Grid (table) you can format the table and determine if the user can add rows.
|
| HTML | Create and view HTML content, which can be used in any type of indicator.
**Note**
The following HTML tags are not permitted: `blockquote`, `del`, `dd`, `div`, `dl`, `dt`, `fieldset`, `form`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `hr`, `iframe`, `ins`, `li`, `math`, `noscript`, `ol`, `pre`, `p`, `script`, `style`, `table`, `ul`, `address`, `article`, `aside`, `canvas`, `details`, `dialog`, `figcaption`, `figure`, `footer`, `header`, `hgroup`, `main`, `nav`, `output`, `progress`, `section`, `video`.
The following CSS tags are not permitted: `background-color`, `text-align`, `font-size`, `font-family`, `font-weight`, `color`, `line-height`, `border-style`, `border`, `page-break-inside`, `tablelayout`, `padding`, `background-size`, `display`, `padding-top`, `padding-right`, `padding-bottom`, `padding-left`, `text-size-adjust`, `break-inside`, `word-break`, `width`, `height`, `-ms-text-size-adjust`, `-webkit-text-size-adjust`.
|
| Long text |

- Long text is analyzed and tokenized, and entries are indexed as individual words, enabling you to perform advanced searches and use wildcards.

- Long text fields can't be sorted and used in graphical dashboard widgets.

- While editing a long text field, pressing Enter will create a new line (case is insensitive).

Add a placeholder, if required.
|
| Markdown | Add markdown-formatted text as a template, which will be displayed to users in the field after the indicator is created. Markdown lets you add basic formatting to text to provide a better end-user experience. |
| Multi select/Array | Select the following options:

- Multi-select from a prefilled (static) list

- An empty array field for the user to add one or more values as a comma-separated list

Add a placeholder, if required.
|
| Number | Can contain any number. Default is 0. |
| Role | The role assigned to the indicator. Determines which users (by role) can view the indicator. |
| Short text |

- Short text is treated as a single unit of text and is not indexed by word. Advanced search, including wildcards, is not supported.

- Short text fields are case-sensitive by default, but can be changed to case-insensitive when creating the field.

- While editing a short text field, pressing Enter will save the change.

- Maximum length 60,000 characters

[only XSIAM]

Recommended use is one-word entries, such as username and email address.
Select a placeholder, if required.
|
| Single select | Select a value from a list of options. Add comma-separated values. |
| Tags | Accepts a single tag or a comma-separated list, not case-sensitive.
Add a placeholder, if required.
|
| URL | Add a URL when completing the field. |
| User | A user in Cortex XSIAM. |

[/only]

[only AGENTIX]

Recommended use is one-word entries, such as username and email address.
|
| Single select | Select a value from a list of options. Add comma-separated values. |
| Tags | Accepts a single tag or a comma-separated list, not case-sensitive.
Add a placeholder, if required.
|
| URL | Add a URL when completing the field. |
| User | A user in Cortex AgentiX. |

[/only]

**How to create a field**

1. Select **Settings** → **Configurations** → **Object Setup** → **Indicators** → **Fields** → **New Field**.
2. Select the relevant field type.
3.  Complete the following fields (if relevant):

| Parameter | Description |
|---|---|
| Mandatory | If selected, this field is mandatory when used in a form. |
| Field Name | A meaningful display name for the field. After you type a name, you will see below the field that the **Machine name** is automatically populated. The field’s machine name is applicable for searching and the CLI. |
| Tooltip | An optional tooltip for the field. |
4. In the Basic Settings tab, define the values (according to the selected field type).
5.  In the **Attributes** tab define the following:

[only XSIAM]

| Field | Description |
|---|---|
| Script to run when field value changes | The script dynamically changes the field value when script conditions are met. For a script to be available, it must have the **`field-change-triggered-indicator`** tag when defining the script. For more information, see [Indicator field trigger scripts](create-an-indicator-field/indicator-field-trigger-scripts.md). |
| Add to all indicator types | This option is selected by default, which means this field is available to use in all indicator types.
Clear the checkbox to associate this field with a subset of indicator types.
|
6. Save the field.
7. (Optional) In the indicator type, map custom indicator fields, so an indicator field is automatically updated, without the analyst having to manually change it.

[/only]

[only AGENTIX]

| Field | Description |
|---|---|

\| Script to run when field value changes | The script dynamically changes the field value when script conditions are met. For a script to be available, it must have the **`field-change-triggered-indicator`** tag when defining the script. For more information, see [Indicator field trigger scripts](create-an-indicator-field/indicator-field-trigger-scripts.md). | | Add to all indicator types |

This option is selected by default, which means this field is available to use in all indicator types.

Clear the checkbox to associate this field with a subset of indicator types.

\| 6. Save the field. 7. (Optional) In the indicator type, map custom indicator fields, so an indicator field is automatically updated, without the analyst having to manually change it.

[/only]
