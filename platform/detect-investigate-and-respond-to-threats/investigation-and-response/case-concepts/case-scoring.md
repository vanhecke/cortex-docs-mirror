# Case scoring
> Learn how Cortex scores cases using rules, SmartScore, and manual input.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-scoring, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/case-concepts/case-scoring, cortex-cloud-posture-management/cases-and-issues/case-concepts/case-scoring, cortex-cloud-runtime-security/cases-and-issues/case-concepts/case-scoring, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-scoring

A case score is a numeric value that indicates the urgency of a case. Scoring can help you to streamline the process of prioritizing and investigating your cases, and help you to identify the cases that require immediate attention.

### **Types of scoring**

Cortex uses the following scoring methods:

*   **Rule-based scoring:** The score is determined by user-defined scoring rules that match the issues linked to the case.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

    You create scoring rules that define scores for issues with specific attributes or assets. You can base scoring rules on:

    * Hostnames
    * Asset objects, such as asset names, classes, categories, groups, providers, and business application names.
    * IP addresses
    * Users
    *   Active Directory, or Azure groups and organization units

        (Requires the Cloud Identity Engine to be configured).

[/only]

[only AGENTIX]

    You create scoring rules that define scores for issues with specific attributes. You can base scoring rules on:

    * Hostnames
    * IP addresses
    * Users

[/only]

    When an issue is created, Cortex searches for scoring rules that match the issue. An issue can match multiple rules or sub-rules. If a match is found, Cortex assigns the scores of the matching rules to the issue. If multiple rules match the issue, the issue score is an aggregation of the rule scores. By default, a score is applied only to the first issue in the case that matches the defined rule and sub-rule.

    You can create a rule hierarchy by setting up sub-rules. If an issue matches one or more sub-rules, the sub-rule scores are also aggregated in the issue score. However, a sub-rule score is only applied to an issue if the top-level rule was a match.

[only XSIAM]

    To determine the case score, Cortex XSIAM calculates the combined issue score total for all issues in the case. You can see a breakdown of the score by clicking on the score in the details pane.
*   **SmartScore:** The score is automatically calculated, based on machine learning.

    SmartScore relies on machine learning, statistical analysis, case attributes, and cross-customer insights to identify high-risk cases. When an issue is created, Cortex XSIAM calculates the SmartScore according to the compiled data.
* **Manual scoring:** The score is defined by the user.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

    To determine the case score, Cortex calculates the combined issue score total for all issues in the case. You can see a breakdown of the score by clicking on the score in the details pane.
* **Manual scoring:** The score is defined by the user.

[/only]

### **How Cortex assigns the score**

[only XSIAM XDR CLOUD-RT AGENTIX]

For Cortex to provide effective rule-based scores, you must define accurate scoring rules that are suitable for your environment and workflows.

[/only]

[only CLOUD-PM]

**Note:**
For Cortex Cloud to provide effective rule-based scores, you must define accurate scoring rules that are suitable for your environment and workflows.

[/only]

When a case is created, Cortex searches for a match between your scoring rules and the issues linked to a case. If a match is found, a rule-based score is assigned.

[only XSIAM]

**Note:**
* SmartScore requires sufficient data to calculate and display the score. On first activation, this can take up to 48 hours. If sufficient data is not available, no score is assigned.
* If no match is found and there is sufficient data available, Cortex XSIAM assigns a SmartScore. If Cortex XSIAM doesn't have sufficient data to assign a score, you can manually assign a score.
* To enable Cortex XSIAM to automatically assign a score to a case, you must enable SmartScore and define scoring rules. For more information, see [Set up case scoring](../../../configure-cortex-xsiam/customize-cases-and-issues/set-up-case-scoring.md).

[/only]

You can view the assigned score on the **Cases** page.

[only CLOUD-PM CLOUD-RT]

### Case starring

To help you focus on the most important cases, you can star a case. Starring enables you to narrow down the scope of cases on the **Cases** page. Cortex identifies starred cases with a purple star.

You can star cases manually, or create a starring configuration. A starring configuration automatically categorizes and stars cases that contain issues with specific attributes. For example, you can define a starring configuration that stars all issues containing specific assets, hosts, or business application names. If an issue matches the attributes in the starring configuration, the issue and case linked to the issue are starred.

You can manage all starring configurations under Case & Issues → Case Configuration → **Starred Issues**. For more information see [Create a starring configuration](../../../configure-cortex-xdr/customize-cases-and-issues/create-a-starring-configuration.md).

[/only]
