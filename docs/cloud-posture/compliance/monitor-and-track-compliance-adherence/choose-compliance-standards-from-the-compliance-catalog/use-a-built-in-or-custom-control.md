# Use a built-in or custom control

Path: Cortex Cloud Posture Management > Compliance > Monitor and track compliance adherence > Choose compliance standards from the compliance catalog > Use a built-in or custom control
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/compliance/monitor-and-track-compliance-adherence/choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-control
Products: cortex-cloud-posture, cortex-cloud
Summary: Add built-in controls or create and manage custom controls for custom standards.
When using custom standards, you can use built-in controls or create custom controls and then associate them with detection rules.

## Add a built-in control to a custom standard

Cortex Cloud provides built-in controls that cannot be edited or deleted. When you edit or create a custom standard you can add the built-in controls.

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

You can associate custom compliance controls with workload security and cloud security rules. This can be done during rule creation or editing.

> **Note:** **NOTE**
>
> **Note:** Custom rules can only be associated with custom compliance controls.

The following table summarizes which rule types support custom compliance controls:

|  | OOTB rules | Custom rules |
| --- | --- | --- |
| **Cloud workload rules** | N/A | When creating or editing custom cloud workload rules, you can associate custom compliance controls with them. |
| **Cloud security rules** |  |  |
> **Note:**
> You can only associate custom compliance controls to the following cloud security rule types: ConfigIdentityAI
 | You can edit existing out-of-the-box cloud security rules and associate custom compliance controls with them. | When creating or editing custom cloud cloud security rules, you can associate custom compliance controls with them. |

When creating or editing a cloud workload or cloud security rule, associate a custom compliance control.

1. Navigate to **Posture Management → Rules & Policies → Rules → Cloud Workload** or **Cloud Security**.
2. Do one of the following:
   1. Click **Create Policy** to create a new policy.
   2. Search for an existing rule, click it, then select **Edit**.
3. In **Overview → Compliance Controls**, click **Add** to add compliance controls:.
4. Click **Add**, select one or more custom compliance controls, then click **Assign**.
5. Save your changes. The custom detection rule is assigned to the custom control.

## Manage existing controls

Existing compliance controls can be managed from **Posture Management → Compliance → Controls Catalog.**

### Edit or delete a custom control

Custom controls can be edited or deleted. Right click on a control or select  from the control's side pane to access the **Edit** and **Delete** options. When editing a control, you can update all its parameters.

### Clone a control

All controls can be cloned using the **Save as new** option. Right click on a control or select  from the control's side pane to access the option to **Save as new**. When cloning a control, you can update all its parameters. By default the original built-in control name is used with “_copy“ appended.
