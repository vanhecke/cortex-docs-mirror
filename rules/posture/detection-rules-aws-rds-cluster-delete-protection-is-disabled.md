# AWS RDS cluster delete protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_CLUSTER
Clouds: AWS
FID: 60000594
FType: AWS RDS cluster delete protection is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-cluster-delete-protection-is-disabled

## Description

AWS RDS clusters lacking delete protection are vulnerable to accidental or malicious deletion, leading to significant data loss and service disruption. RDS delete protection is a crucial security setting within the AWS Relational Database Service that prevents the unintended removal of database clusters. Disabling this protection exposes the database to unauthorized deletion, potentially resulting in a major outage and data breach. Disabling delete protection removes a critical safeguard against both accidental and intentional actions. An attacker could exploit this misconfiguration to delete the database instance, rendering services unavailable and potentially leading to data exfiltration or ransom demands. The absence of this protection increases the risk of irreversible data loss, impacting business operations and potentially violating compliance requirements. The impact of a compromised RDS cluster without delete protection includes significant downtime, data loss, and potential financial and reputational damage. Maintaining delete protection ensures data resilience and minimizes the risk of accidental or malicious deletion. Enabling this protection is a fundamental best practice for maintaining the availability and integrity of critical database resources. To mitigate this risk, ensure delete protection is enabled on all RDS clusters. Regularly review and audit RDS configurations to identify and remediate instances where this protection is missing. Implement robust change management processes to prevent accidental disabling of delete protection. Consider implementing additional security controls, such as multi-factor authentication and access controls, to further enhance protection.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the Amazon RDS dashboard Click on the DB clusters Select the reported DB cluster Click on the 'Modify' button In Modify DB cluster page, In the 'Additional configuration' section, Check the box 'Enable deletion protection' for Deletion protection.
