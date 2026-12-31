# AWS EBS Snapshot with access for unmonitored cloud accounts
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EBS_SNAPSHOT
Clouds: AWS
FID: 60000050
FType: AWS EBS Snapshot with access for unmonitored cloud accounts
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ebs-snapshot-with-access-for-unmonitored-cloud-accounts

## Description

Unmonitored cloud accounts possessing access to Amazon Elastic Block Store (EBS) snapshots represent a significant security risk. EBS snapshots containing sensitive data could be accessed and potentially exfiltrated by unauthorized entities if permissions are granted to unmonitored accounts. The EBS snapshot service allows for granular access control management through the use of AWS Identity and Access Management (IAM). However, improperly configured access controls, such as granting 'read' or 'write' permissions to accounts not actively monitored by security posture management (CSPM) system Cortex Cloud, expose your data to potential compromise. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive information stored within the snapshots. A breach resulting from this misconfiguration could lead to data loss, regulatory fines, and reputational damage. Maintaining a strong security posture demands careful management of EBS snapshot access. Restricting access only to explicitly trusted and monitored accounts minimizes the attack surface and enhances data protection. To mitigate this risk, regularly review and audit EBS snapshot permissions. Ensure that only explicitly trusted and monitored cloud accounts possess access. Implement least privilege access control and regularly review your account monitoring strategy to ensure comprehensive coverage.

## Remediation

Manual steps: EBS Snapshot - Manual remediation steps: Sign in to the AWS console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Access the EC2 service, navigate to 'Snapshots' under 'Elastic Block Store' in left hand menu. Select the identified 'EBS Snapshot' and select the tab 'Permissions'. Review and delete the AWS Accounts which should not have read access.
