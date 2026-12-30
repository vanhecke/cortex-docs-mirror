# Create effectiveness rules

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Exposure management > Security controls > Create effectiveness rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/security-controls/create-effectiveness-rules
Products: cortex-xsiam, exposure-management
Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent triaging issues manually.

> **Note:** ### Note
>
> **Note:** Only users with the role Exposure Management Administrator can create effectiveness rules.

Follow the steps below to create an effectiveness rule:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:
   * **Name**: e.g., NGFW-Effective-Rule
   * **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
   * **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW).
   * **Vulnerability IDs**: Enter the vulnerability IDs to include in the rule.
   *   **Effectiveness Level**: Set to **Effective** if the Controls address the vulnerability.\
       

       <figure><figcaption></figcaption></figure>
3. **Review and Save** the rule. After it is in effect, any new finding that matches these criteria will automatically have its effectiveness set to **Effective**.
