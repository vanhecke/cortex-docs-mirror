# Create a Custom Rule
> Learn more about SaaS Posture Custom Rules.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/cortex-cloud-saas-security/create-a-custom-rule, cortex-cloud-posture-management/saas-security/saas-security/create-a-custom-rule, cortex-cloud-runtime-security/saas-security/saas-security/create-a-custom-rule

Custom Detection Rules help you create rules for specific scenarios to help you remediate SaaS application misconfigurations. Follow the steps below to Create, Update or Delete Custom Rules.

### Create a Custom Rule

1. Navigate to **Cloud Security > Rules and Policies**.
2. Click **Create Rule** and select the SaaS option.
3. Fill in the **Overview** details:
   1. Select the relevant instance/app (e.g., AHA Instance).
   2. Add labels (e.g., label one, label two).
   3. (Optional) Toggle to add remediation steps manually.
   4. (Optional) Attach custom compliance controls if available.
4. Define the Detection Rule: Under Simple Mode, select the Asset Category (e.g., Organization, Account). Build the JSON rule logic using the drop-down fields (e.g., set parameters like Number of admins does not equal 3).
5. Preview and Validate: Click Search to run a preview against existing onboarded assets to verify if the detection rule applies correctly. Step 6: Review the details on the read-only Review Screen and click Save.

### Manage Custom Rules

2. **Read / View a Custom Rule**:
   1. Navigate to the rules list under **Cloud Security > Rules and Policies**.
   2. Locate the created rule by searching for its name or filtering by asset type/provider.
   3. Click on the rule to open the side drawer/card to view its details, associated detection logic, and parameters.
3. **Update / Edit a Custom Rule:**
   1. Locate the custom rule in the rules table.
   2. Click the **Edit** (pencil) icon next to the section or rule you wish to modify.
   3. Update the necessary fields (such as description, labels, or rule criteria).
   4. Re-apply the search on the detection step if rule criteria were changed.
   5. Proceed through to the review screen and click **Save** to update the existing rule.
4. **Copy a Custom Rule**:
   1. Open the existing custom rule edit workflow, outlined above.
   2. Select the Save as **New** option.
   3. Modify the rule name (e.g., add \_copy) since two rules cannot share the exact same name.
   4. Adjust any required settings and click **Save** to generate a separate, new custom rule.
5. **Disable / Delete / Resolve a Rule**: Toggle the rule status to Disabled in the rules table.

**Note:**
Disabling an active custom rule stops new issues from generating and automatically resolves existing open issues tied to that rule.

[only XSIAM CLOUD-PM]

You can also use a Custom Rule to create a Custom Policy. Learn about creating [Custom Policies](../rules-and-policies/cloud-security-rules-and-policies/create-and-manage-cloud-security-policies/create-a-cloud-security-policy.md).

[/only]

[only CLOUD-RT]

You can also use a Custom Rule to create a Custom Policy. Learn about creating [Custom Policies](../rules-and-policies/cloud-security-rules-and-policies/create-and-manage-cloud-security-policies/create-a-cloud-security-policy.md)

[/only]
