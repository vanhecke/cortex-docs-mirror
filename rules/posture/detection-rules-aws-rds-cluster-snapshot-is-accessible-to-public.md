# AWS RDS Cluster snapshot is accessible to public

ID: posture/detection-rules-aws-rds-cluster-snapshot-is-accessible-to-public
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible AWS RDS cluster snapshots pose a significant security risk. Unauthorized individuals could download these snapshots and potentially access sensitive data within the databases. AWS RDS manages relational databases, and snapshots are backups of database instances. Misconfiguring snapshot permissions to public allows anyone with an AWS account to access and download them. This enables attackers to obtain sensitive data, potentially leading to data breaches, financial losses, and reputational damage. The impact of this misconfiguration includes unauthorized data access and potential data breaches. Best practices mandate restricting access to RDS snapshots to only authorized users or accounts, preventing unauthorized access and maintaining data confidentiality and integrity. To mitigate this, ensure that RDS cluster snapshots are not publicly accessible. Configure appropriate access control lists (ACLs) or IAM policies to limit access to authorized users and roles only. Regularly review and update snapshot permissions to maintain a secure configuration.

## Response

Manual steps: RDS Database Cluster Snapshot - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to the 'RDS' service Click on 'Snapshots' Under 'Manual' tab select the reported RDS Cluster Click on 'Actions' and select 'Share snapshot' Under 'DB snapshot visibility' select 'Private' Click on 'Save'
