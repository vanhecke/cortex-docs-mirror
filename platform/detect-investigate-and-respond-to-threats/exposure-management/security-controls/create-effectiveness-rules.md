# Create effectiveness rules
Applies to: XSIAM XDR
Topics: exposure-management
Other versions: CLOUD-RT `../../../exposure-management/exposure-management/security-controls/create-effectiveness-rules.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/security-controls/create-effectiveness-rules, cortex-xdr/detect-investigate-and-respond-to-threats/exposure-management/security-controls/create-effectiveness-rules

[only XSIAM]

Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent triaging issues manually.

[/only]

[only XDR]

Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent manually triaging issues.

[/only]

**Note:**
Only users with the role Exposure Management Administrator can create effectiveness rules.

Follow the steps below to create an effectiveness rule:

[only XSIAM]

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:
   * **Name**: e.g., NGFW-Effective-Rule
   * **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
   * **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW).
   * **Vulnerability IDs**: Enter the vulnerability IDs to include in the rule.
   *   **Effectiveness Level**: Set to **Effective** if the Controls address the vulnerability.\

[/only]

[only XDR]

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:

* **Name**: e.g., NGFW-Effective-Rule
* **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
* **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW).
* **Vulnerability IDs**: Enter the vulnerability IDs to include in the rule.
*   **Effectiveness Level**: Set to **Effective** if the Controls address the vulnerability.\

[/only]

3. **Review and Save** the rule. After it is in effect, any new finding that matches these criteria will automatically have its effectiveness set to **Effective**.
