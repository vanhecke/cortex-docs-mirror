# AWS RDS Event subscription All event categories and All instances disabled for DB instance

ID: posture/detection-rules-aws-rds-event-subscription-all-event-categories-and-all-instances-disabled-for-db-instance
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS RDS event subscriptions lacking comprehensive configuration leave organizations vulnerable to undetected database activity. Disabling 'All event categories' and 'All instances' prevents crucial security alerts from being generated, hindering timely response to malicious actions or operational issues. The AWS RDS event subscription service allows users to configure notifications for various database events. Disabling 'All event categories' and 'All instances' prevents monitoring of all database events across all instances within a given RDS instance. This misconfiguration creates a blind spot, allowing attackers to perform unauthorized actions-data breaches, privilege escalation-undetected. The impact of this misconfiguration is the inability to promptly identify and respond to security incidents or operational anomalies within the RDS database. Without comprehensive event monitoring, attackers could remain undetected, potentially leading to data loss, compliance violations, and significant financial losses. Enabling 'All event categories' and 'All instances' provides a comprehensive audit trail, enhancing security posture and operational visibility. To mitigate this risk, enable 'All event categories' and 'All instances' for all AWS RDS event subscriptions. Regularly review and update subscription configurations to ensure all relevant events are monitored. Integrate these alerts into a centralized Security Information and Event Management (SIEM) system for enhanced threat detection and response capabilities.

## Response

Manual steps: RDS Event Subscription - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon RDS Dashboard Click on 'Event subscriptions' (Left Panel) Choose the reported Event subscription Click on 'Edit' On 'Edit event subscription' page, Under 'Details' section; Select 'Yes' for 'Enabled' and Make sure you have subscribed your DB to 'All instances' and 'All event categories' Click on 'Save'
