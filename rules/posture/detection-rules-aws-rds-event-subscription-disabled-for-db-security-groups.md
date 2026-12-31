# AWS RDS event subscription disabled for DB security groups
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_EVENT_SUBSCRIPTION
Clouds: AWS
FID: 60000206
FType: AWS RDS event subscription disabled for DB security groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-event-subscription-disabled-for-db-security-groups

## Description

AWS RDS instances lacking event subscriptions for DB security groups represent a significant security risk. A disabled subscription prevents timely alerts on crucial security events related to these groups, hindering incident response. The RDS event notification system allows for monitoring changes within DB security groups, such as modifications to inbound/outbound rules or membership changes. Without active subscriptions, unauthorized access attempts or misconfigurations within security groups might go undetected, potentially leading to data breaches or unauthorized database access. This lack of visibility creates a substantial window of opportunity for attackers. The impact of this misconfiguration could be severe, resulting in data loss, unauthorized data modification, or complete database compromise. Proactive monitoring through event subscriptions is essential for maintaining database security posture and ensuring rapid detection and response to suspicious activities. To mitigate this risk, enable event subscriptions for all DB security groups. Configure subscriptions to deliver notifications to appropriate channels (e.g., email, SNS topic) and ensure these channels are regularly monitored. Regularly review and update the subscription configurations to ensure they align with evolving security requirements.

## Remediation

Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon RDS Dashboard Click on 'Event subscriptions' (Left Panel) Choose the reported Event subscription Click on 'Edit' On 'Edit event subscription' page, Under 'Details' section; Select 'Yes' for 'Enabled' and Make sure you have subscribed your DB to 'All instances' and 'All event categories' Click on 'Edit'
