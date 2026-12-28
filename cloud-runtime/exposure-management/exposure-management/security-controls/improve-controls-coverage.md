---
tags:
  - exposure-management
  - cortex-cloud
  - cortex-cloud-runtime
---

# Improve controls coverage

The Vulnerability Issues page provides you with control information, to help you evaluate the efficacy of your risk mitigation efforts. The **Vulnerability Issues** table includes fields for **Detected Controls** and **Detected Control Coverage** for each vulnerability issue, so you can filter and sort on these fields. The issue details panel also provides additional information on detected controls and coverage.

1. Navigate to **Vulnerability & Exposure Management** → **Vulnerability Issues**.
2.  On the Vulnerability Issues page, controls information can be found in the following columns:

    **Detected Controls**: Lists the Security controls detected for this issue.

    **Detected Control Coverage**: Summarizes the effectiveness of the control.

    You can filter and sort on these fields as needed.
3. Click on an issue to display the issue details panel. Details about Security controls appear on the **Risk Details** tab. Specifics include which control, if any, was detected, details about the control coverage, and information about recommended steps to improve the coverage.
4.  Select the **Actions** tab and review the list of **Recommended Actions**.

    ![recommended-actions.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-b1189f011198763cda3c8ed871091c9a88805582%2Fd70e8508d251c04e5d1497afed7691abcead6e580bff441b5d43acca71afff66.png?alt=media)

    The Actions tab in a vulnerability issue lists the recommended actions as a set of links. Those links take you to **Cortex Cloud Runtime** page where you can perform the recommended action. For example, if you click **+ Install the Cortex Security Agent**, the system will not automatically install the agent; instead it will open the page where you can install agents. Current available actions are limited to installing the Cortex Security Agent.
5. Click on an action to open the **Cortex Cloud Runtime** page where you can complete that action.
