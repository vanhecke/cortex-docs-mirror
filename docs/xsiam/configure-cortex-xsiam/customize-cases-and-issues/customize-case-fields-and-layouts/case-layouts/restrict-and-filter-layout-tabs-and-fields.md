# Restrict and filter layout tabs and fields

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Customize cases and issues > Customize case fields and layouts > Case layouts > Restrict and filter layout tabs and fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/customize-case-fields-and-layouts/case-layouts/restrict-and-filter-layout-tabs-and-fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-case-fields-and-layouts/case-layouts/restrict-and-filter-layout-tabs-and-fields
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Add display setting to custom layout to restrict the users who can view the content and add filters so that certain tabs and fields are only displayed when specific filter conditions are met.

Use display settings to show only the information that's relevant to each case or issue, and to limit sensitive tabs to the people who need them. You can:

* **Restrict a tab to specific users and user groups.** Other users don't see the tab.
* **Add display filters to a tab.** The tab appears only for cases or issues whose field values match the conditions you define.
* **Add display filters to a field.** The field appears only when its conditions are met.

Display settings are available for custom tabs. System tabs support only **Hide tab**.

> **Note:** Tabs and fields with visibility permissions or display filters show an indicator in the layout builder. Hover over it to see **Restrictions applied**. This indicator doesn't appear when analysts view a case or issue.

### Restrict a tab to specific users and groups

1. Go to **Settings** → **Configurations** → **Object Setup** → **Cases** (or **Issues**) → **Layouts**, and create or edit a layout.
2. Hover over a custom tab name, click the settings button, and select **Display settings**.
3. Under **Tab visibility permissions**, select **Specific users & groups**.
4. Search for and select one or more users or user groups. You must select at least one user or group.
5. Click **Set**, and then save the layout.

### Add display filters to a tab

1. Go to **Settings** → **Configurations** → **Object Setup** → **Cases** (or **Issues**) → **Layouts**, and create or edit a layout.
2. Hover over a custom tab name, click the settings button, and select **Display settings**.
3. Under **Display filters**, click **Add filter**.
4. Select a field, an operator, and a value.
5. To add a condition that must also be true (AND), click **Add filter** again. To add an alternative condition (OR), click **⊕** at the end of the row.
6. Click **Set**, and then save the layout.

### Add display filters to a field

1. In the layout builder, select a field in a section.
2. Click **More actions** (⋮), and select **Display filters**.
3. Under **Display filters**, click **Add filter**.
4. Select a field, an operator, and a value.
5. To add a condition that must also be true (AND), click **Add filter** again. To add an alternative condition (OR), click **⊕** at the end of the row.
6. Click **Set**, and then save the layout.

### Examples

**Example: Show a Cloud investigation tab only for cloud issues**

Create a **Cloud investigation** tab on your issue layout, with cloud-specific fields and widgets. This tab should appear only when the issue involves a cloud resource.

An issue is cloud-related if it has any cloud details. Therefore, the tab appears if any one of the the filter conditions is true.

**To set up the filter:**

1. In the issue layout, open the **Cloud investigation** tab's settings and select **Display settings**.
2. Under **Display filters**, add these conditions and join them with **OR**:
   * **Cloud account ID** **Is not empty**
   * **OR** **Cloud instance ID** **Is not empty**
   * **OR** **Cloud resource type** **Is not empty**
3. Select **Set**, and then save the layout.

**Example: Show a tab for risky cloud identity issues**

Create a **Cloud identity review** tab only for high-impact issues that involve a cloud identity, join the conditions with **AND**. The tab appears only when every condition is true:

* **Cloud identity type** **Is not empty**
* **AND** **Severity** **Equals** **Critical**
