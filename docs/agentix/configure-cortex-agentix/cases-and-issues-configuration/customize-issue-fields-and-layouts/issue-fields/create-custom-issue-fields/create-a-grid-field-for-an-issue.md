# Create a grid field for an issue

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Cases and issues configuration > Customize issue fields and layouts > Issue fields > Create custom issue fields > Create a grid field for an issue
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-issue-fields-and-layouts/issue-fields/create-custom-issue-fields/create-a-grid-field-for-an-issue
Products: cortex-agentix
Summary: Create a Cortex AgentiX grid field to capture and edit tabular issue data.
The grid field enables you to view and edit a table. You can add a grid field to a custom issue layout.

1. Select **Settings** → **Configurations** → **Object Setup** → **Issues** → **Fields** → **New Field**.
2. In the **New Issue Field** window under **Field Type**, select **Grid (table)**.
3.  Complete the following parameters:

| Parameter | Description |
| --- | --- |
| Field Name | Name for the grid field. |
| Tooltip | (Optional) A brief descriptive message that explains what the field is and how to use it. |
| User can add rows | (Optional) Enables users to add/remove rows in the grid. |
4.  In the **Grid** tab, add or remove rows and columns.

    How you design the grid determines how it appears to users. If you select **user can add rows**, the user can add rows but not columns.
5.  Configure each column by selecting the required field types, such as short text, Boolean, URL, etc. You can move the columns, rename, and add values.

    If you select the **Lock** check box, the value for that field is static (not editable). If you do not select the **Lock** check box (default), users can perform inline editing.
6. Click **Save**.
