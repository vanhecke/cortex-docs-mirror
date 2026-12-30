# AWS DynamoDB table deletion protection is disabled

ID: posture/detection-rules-aws-dynamodb-table-deletion-protection-is-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS DynamoDB tables lacking deletion protection are susceptible to accidental or malicious deletion, leading to significant data loss and service disruption. DynamoDB's deletion protection feature safeguards against unintended table removal. Disabling this protection increases the risk of data breaches and compliance violations. The AWS DynamoDB service offers a setting to enable deletion protection for each table. Disabling this setting removes a crucial safeguard against accidental or malicious deletion. An attacker could exploit this misconfiguration to delete critical data, impacting application functionality and potentially causing significant financial and reputational damage. The impact of this misconfiguration ranges from minor inconvenience to a complete loss of business-critical data, depending on the table's contents. Enabling deletion protection minimizes this risk by requiring explicit action to delete a table, providing an additional layer of security and operational control. It aligns with best practices for data protection and ensures business continuity. To mitigate this risk, ensure deletion protection is enabled for all AWS DynamoDB tables. Regularly review table configurations and implement automated checks to detect and alert on tables without this protection enabled. Consider using infrastructure-as-code (IaC) to enforce this configuration consistently across all environments.

## Response

Manual steps: Amazon DynamoDB Table - Manual remediation steps: To enable a Dynamodb table with deletion protection, follow these steps: Sign into the AWS console and navigate to the DynamoDB console. In the navigation pane, under 'Tables', locate the table you want to enable deletion protection for and select it. In the table details page, under the 'Additional settings' tab, go to the 'Deletion protection' section and click on 'Turn on'. Under the confirmation screen, click on 'Confirm'.
