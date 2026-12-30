# Assess case severity and score

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Analyze and resolve cases > Establish case context > Assess case severity and score
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/establish-case-context/assess-case-severity-and-score
Products: cortex-xsiam
Summary: Assess and update Cortex XSIAM case severity and scores to prioritize response.
You can review the severity and score assigned to the case, and update them if necessary.

> **Note:** **RBAC permissions**
>
> **Note:** To change the severity of a case or issues, you must have the **Change Severity** sub permission for **Cases and Issues**. This permission is enabled by default for roles with **View/Edit** permission for **Cases and Issues**.

### Review case severity

In Cortex XSIAM the severity value indicates the urgency of a case. Possible values are **Critical**, **High**, **Medium**, and **Low**. Click on the assigned severity to change the value.

### Review the case score

The assigned case score is displayed in the cases header. This score indicates the urgency and impact of the case.

Click on the case score to see the assigned scoring method. For more information about scoring types and how Cortex XSIAM assigns a score, see [Case scoring](../../case-concepts.md).

### See a breakdown of the score

You can see details about the scoring method and the assigned score.

1. On the **Cases** page, click on the menu icon to switch to the detailed view.
2. Click on an assigned score.

If you are not satisfied with the score, you can change the scoring method or overwrite the score by setting the score manually. If you see a discrepancy with the assigned score, consider the following:

* For rule-based scores, revise your scoring rules.
* For SmartScores, help to improve the accuracy of SmartScore. **Give feedback** by hovering over the displayed score.

### Change the scoring method or set the score manually

You can change the default scoring method. In addition, if Cortex XSIAM was unable to assign a score, you can set the score manually.

1.  Click on the assigned score.

    If no score was assigned, in the case investigation pane, click the more options icon and select **Manage Score**.
2. Select a different scoring method, or click **Set score manually** and define a new score.
