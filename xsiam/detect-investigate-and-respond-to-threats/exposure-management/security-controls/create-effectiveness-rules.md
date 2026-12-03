---
tags:
  - cortex-xsiam
  - exposure-management
---

# Create effectiveness rules

Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent triaging issues manually.

{% hint style="info" %}
### Note

Only users with the role Exposure Management Administrator can create effectiveness rules.
{% endhint %}

Follow the steps below to create an effectiveness rule:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:
   * **Name**: e.g., NGFW-Effective-Rule
   * **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
   * **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW).
   * **Vulnerability IDs**: Enter the vulnerability IDs to include in the rule.
   *   **Effectiveness Level**: Set to **Effective** if the Controls address the vulnerability.\
       <br>

       <figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-bd1714ab2d0f892da284f15ff5867f35dbc25c1f%2Fimage%20(40).png?alt=media" alt=""><figcaption></figcaption></figure>
3. **Review and Save** the rule. After it is in effect, any new finding that matches these criteria will automatically have its effectiveness set to **Effective**.
