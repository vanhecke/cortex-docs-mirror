# AWS DynamoDB table point-in-time recovery (PITR) disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DYNAMODB_TABLE
Clouds: AWS
FID: 60000875
FType: AWS DynamoDB table point-in-time recovery (PITR) disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dynamodb-table-point-in-time-recovery-pitr-disabled

## Description

AWS DynamoDB tables lacking point-in-time recovery (PITR) are vulnerable to data loss from accidental deletions or writes. Enabling PITR ensures continuous backups, providing a recovery mechanism for data restoration. The AWS DynamoDB service allows PITR to be enabled at the table level. Disabling PITR removes this crucial data protection mechanism. Without PITR, accidental data modifications or deletions become irreversible, leading to potential data breaches, service disruptions, and significant financial losses. Attackers could exploit this lack of protection to tamper with or erase sensitive information. Data loss from an unprotected AWS DynamoDB table could lead to significant financial repercussions, regulatory non-compliance, and reputational damage. Enabling PITR is a critical security best practice to ensure business continuity and data resilience. The cost of recovering from data loss significantly outweighs the cost of implementing PITR. To mitigate this misconfiguration, proactively enable PITR on all AWS DynamoDB tables. Regularly audit AWS DynamoDB configurations to ensure PITR remains enabled. Implement automated monitoring and alerting for any changes to PITR settings, enabling prompt remediation of accidental disabling.

## Remediation

Manual steps: Amazon DynamoDB Table - Manual remediation steps: To enable Point-in-Time Recovery (PITR) for a DynamoDB table, you can follow these steps: Sign in to the AWS Management Console. Navigate to the DynamoDB service. Click on the 'Tables' in the left navigation pane. Select the table you want to enable Point-in-Time Recover (PITR) for. Switch to the 'Backups' tab and click on 'Edit' next to Point-in-time recovery. Click on the 'Turn on point-in-time recovery' check box and Click on 'Save changes'.
