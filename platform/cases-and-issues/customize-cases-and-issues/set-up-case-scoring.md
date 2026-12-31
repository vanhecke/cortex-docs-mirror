# Set up case scoring
> Configure how Cortex calculates case scores.
Applies to: CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../configure-cortex-xdr/customize-cases-and-issues/set-up-case-scoring.md`; XSIAM `../../configure-cortex-xsiam/customize-cases-and-issues/set-up-case-scoring.md`
src: cortex-cloud-posture-management/cases-and-issues/customize-cases-and-issues/set-up-case-scoring, cortex-cloud-runtime-security/cases-and-issues/customize-cases-and-issues/set-up-case-scoring, cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-your-cases/set-up-case-scoring

[only CLOUD-PM CLOUD-RT]

To set up case scoring you need to define scoring rules.

[/only]

[only AGENTIX]

To set up case scoring, you need to define scoring rules.

[/only]

## **Enable and define scoring rules**

1.  Select Cases & Issues → Case Configuration → **Case Scoring** → **Scoring Rules** and enable **User Scoring Rules**.

    The **Scoring Rules** table displays the user-defined rules and sub-rules.
2. Click **Add Scoring Rule**.
3.  In the **Create New Scoring Rule** dialog, define the rule criteria:

[only CLOUD-PM CLOUD-RT]

    1. Under **Rule Name**, enter a unique name for your rule.
    2. Under **Score**, define the score that Cortex should apply to issues that matching the rule criteria.
    3. Under **Base Rule**, select whether to create a top-level rule (labeled **Root**) or a sub-rule (labeled _**Rule Name (ID:#)**_). By default, rules are defined at the root level.
    4.  Select or deselect **Apply score only to first issue of case**.

        By selecting this option you choose to apply the score only to the first issue that matches the defined rule. Subsequent issues of the same case will not receive a score from this rule. By default, a score is applied only to the first issue that matches the defined rule and sub-rule.
    5.  In the issue table, use the filters to define the attributes you want to include in the rule match criteria. For example, you can select issues with High severity, issues by category, or issues associated with certain assets or asset providers.

### Tip
Right-click an issue field to add it as match criteria.

    **Example**:

    With this rule, Cortex assigns a score of 30 to any Cortex BIOC issues with a severity level of Critical:

[/only]

[only AGENTIX]

    1. Under **Rule Name**, enter a unique name for your rule.
    2. Under **Score**, define the score that Cortex AgentiX should apply to issues that match the rule criteria.
    3. Under **Base Rule**, select whether to create a top-level rule (labeled **Root**) or a sub-rule (labeled _**Rule Name (ID:#)**_). By default, rules are defined at the root level.
    4.  Select or deselect **Apply score only to first issue of case**.

        By selecting this option, you choose to apply the score only to the first issue that matches the defined rule. Subsequent issues of the same case will not receive a score from this rule. By default, a score is applied only to the first issue that matches the defined rule and sub-rule.
    5.  In the issue table, use the filters to define the attributes you want to include in the rule match criteria. For example, you can select issues with High severity, issues by category, or issues associated with certain assets or asset providers.

        Right-click an issue field to add it as match criteria.

    Example

    With this rule, Cortex AgentiX assigns a score of 30 to any issue domain with a severity level of Critical:

[/only]

    * Score = 30
    * Base Rule = Root
    *   Filters:

[only CLOUD-PM CLOUD-RT]

        `Issue Source=XDR BIOC AND Severity=Critical`
4.  Click **Create**.

[/only]

[only AGENTIX]

        `Issue Domain=Security AND Severity=Critical`
4.  Click **Create**.

[/only]

    You are automatically redirected to the **Scoring Rules** table.
5.  In the **Scoring Rules** table, click **Save** to save your scoring rule.

### Note
For scoped users, a small lock icon indicates that you don't have permissions to edit a rule.

## **Revise existing scoring rules**

In the Scoring Rules table, take the following actions to review your rules and sub-rules:

* Use the arrows to rearrange rule priorities. Make sure to click **Save** after any changes.
* Select one or more rules and right-click to see the available actions.
