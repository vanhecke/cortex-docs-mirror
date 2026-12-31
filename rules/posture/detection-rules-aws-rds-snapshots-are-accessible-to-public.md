# AWS RDS snapshots are accessible to public
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_SNAPSHOT
Clouds: AWS
FID: 60000031
FType: AWS RDS snapshots are accessible to public
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-snapshots-are-accessible-to-public

## Description

AWS RDS snapshots that is publicly accessible pose a significant security risk. Unauthorized individuals could download these snapshots, potentially exposing sensitive database information. AWS RDS snapshots are backups of your database instances. By default, they should only be accessible within your AWS account. Making them public removes this crucial access control, enabling anyone to download and potentially exploit the data within. This could lead to data breaches, unauthorized access, and significant compliance violations. The impact of this misconfiguration could be severe, resulting in data loss, financial penalties, and reputational damage. Maintaining restricted access to RDS snapshots is essential for data protection and compliance. Strong access controls prevent unauthorized access and limit the potential blast radius of a compromise. To mitigate this risk, ensure that all RDS snapshots have appropriate access controls applied, restricting access only to authorized users and resources within your AWS account. Regularly review snapshot permissions and implement automated checks to detect and alert on any accidental public exposure.

## Remediation

Manual steps: RDS Database Snapshot - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to the 'snapshots' section under 'RDS' service For the reported RDS snapshots, select 'Share snapshot' under 'Actions' Select 'Private' under 'DB snapshot visibility' Click on 'Save'
