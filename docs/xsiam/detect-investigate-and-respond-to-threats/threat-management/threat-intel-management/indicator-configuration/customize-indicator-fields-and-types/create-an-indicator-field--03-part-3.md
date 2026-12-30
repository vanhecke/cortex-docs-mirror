# Create an indicator field

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Threat Intel Management > Indicator configuration > Customize indicator fields and types > Create an indicator field
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/customize-indicator-fields-and-types/create-an-indicator-field
Products: cortex-xsiam
Summary: Create custom fields to store additional threat indicator information.
Part: 3 of 3


**How to create a field**

1. Select **Settings** → **Configurations** → **Object Setup** → **Indicators** → **Fields** → **New Field**.
2. Select the relevant field type.
3.  Complete the following fields (if relevant):

| Parameter | Description |
| --- | --- |
| Mandatory | If selected, this field is mandatory when used in a form. |
| Field Name | A meaningful display name for the field. After you type a name, you will see below the field that the **Machine name** is automatically populated. The field’s machine name is applicable for searching and the CLI. |
| Tooltip | An optional tooltip for the field. |
4. In the Basic Settings tab, define the values (according to the selected field type).
5.  In the **Attributes** tab define the following:

| Field | Description |
| --- | --- |
| Script to run when field value changes | The script dynamically changes the field value when script conditions are met. For a script to be available, it must have the **`field-change-triggered-indicator`** tag when defining the script. For more information, see [Indicator field trigger scripts](create-an-indicator-field/indicator-field-trigger-scripts.md). |
| Add to all indicator types | This option is selected by default, which means this field is available to use in all indicator types. |
Clear the checkbox to associate this field with a subset of indicator types.
                                                                                                                           |
6. Save the field.
7. (Optional) In the indicator type, map custom indicator fields, so an indicator field is automatically updated, without the analyst having to manually change it.
