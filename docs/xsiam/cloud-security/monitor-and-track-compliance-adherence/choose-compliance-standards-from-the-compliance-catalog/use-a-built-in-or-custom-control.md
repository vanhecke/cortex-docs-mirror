# Use a built-in or custom control

Path: Cortex XSIAM Documentation > Cloud Security > Monitor and track compliance adherence > Choose compliance standards from the compliance catalog > Use a built-in or custom control
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/monitor-and-track-compliance-adherence/choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-control
Products: cortex-xsiam
Summary: Add built-in controls or create and manage custom controls for custom standards in Cortex XSIAM.
When using custom standards, you can use built-in controls or create custom controls and then associate them with detection rules.

## Add a built-in control to a custom standard

Cortex XSIAM provides built-in controls that cannot be edited or deleted. When you edit or create a custom standard you can add the built-in controls.

## Create a custom control to use in a custom standard

You can create a new control that is tailored to your own business needs, standards, and organizational policies to use in a custom standard.

1. In the **Controls** catalog, click **+ Create Control**.
2. Define control metadata, including:
   * **Category**: You can select an existing category or create a new category by typing a new category name. To add a new category, type its name. You can enter any text for categories and subcategories. We automatically trim extra spaces and save your input in title case (e.g., "my custom category" → "My Custom Category").
   * **Sub category** (optional): You can select an existing subcategory or create a new subcategory by typing a new subcategory name. To add a new subcategory, type its name.
   * **Control name**: Provide a name for the control.
   * **Description** (optional): Provide a description.
   * **Select custom standards**: Select one or more custom standards with which the control should be associated.
3. Click **Create**.
4. Assign a custom detection rule to the control. See [Associate a custom control to a detection rule](#associate-a-custom-control-to-a-detection-rule).

## Associate a custom control to a detection rule

You can associate custom compliance controls with workload security and cloud security rules. This tailors compliance checks to your organization’s needs. You can associate controls while creating custom rules. You can also associate them when editing custom or built-in rules.

> **Note:** **NOTE**
>
> **Note:** Custom rules can only be associated with custom compliance controls.

The following table summarizes supported rule associations.

| Rule type | Built-in rules | Custom rules |
| --- | --- | --- |
| **Cloud workload rules** | Not applicable. | Associate custom compliance controls while creating or editing custom cloud workload rules. |
| **Cloud security rules** | Associate custom compliance controls while editing built-in cloud security rules. | Associate custom compliance controls while creating or editing custom cloud security rules. |

> **Note:** **NOTE**
>
> **Note:** You can associate custom compliance controls only with `ConfigIdentityAI` cloud security rules.

To associate a custom compliance control:

1. Go to **Posture Management → Rules & Policies → Rules → Cloud Workload** or **Cloud Security**.
2. Create a custom policy, or edit an existing rule.
3. In **Overview → Compliance Controls**, click **Add**.
4. Select one or more custom compliance controls.
5. Click **Assign**.
6. Save your changes.

## Manage existing controls

Existing compliance controls can be managed from **Posture Management → Compliance → Controls Catalog.**

### Edit or delete a custom control

Custom controls can be edited or deleted. Right click on a control or select  from the control's side pane to access the **Edit** and **Delete** options. When editing a control, you can update all its parameters.

### Clone a control

All controls can be cloned using the **Save as new** option. Right click on a control or select  from the control's side pane to access the option to **Save as new**. When cloning a control, you can update all its parameters. By default the original built-in control name is used with “_copy“ appended.
