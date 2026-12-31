# AWS DMS replication instance automatic version upgrade disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DMS_REPLICATION_INSTANCE
Clouds: AWS
FID: 60000732
FType: AWS DMS replication instance automatic version upgrade disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dms-replication-instance-automatic-version-upgrade-disabled

## Description

AWS Database Migration Service (DMS) replication instances without automatic minor version upgrades are vulnerable to security risks. Outdated software exposes these instances to known exploits and vulnerabilities, potentially leading to data breaches or service disruptions. The DMS replication instance is a compute resource crucial for database migration and replication. Disabling automatic minor version upgrades prevents the instance from receiving critical security patches and performance improvements. This misconfiguration increases the attack surface, allowing attackers to exploit known vulnerabilities in older software versions. A successful attack could compromise sensitive data during migration or ongoing replication, leading to data breaches, regulatory non-compliance, and significant financial losses. Enabling automatic upgrades ensures the replication instance benefits from the latest security updates and performance enhancements, minimizing these risks. To mitigate this, enable the automatic minor version upgrade feature for all DMS replication instances. Regularly review and update the instance's software version to ensure it is always running the latest, secure version. Implement a monitoring system to alert on instances where automatic updates fail.

## Remediation

Manual steps: AWS DMS Replication Instance - Manual remediation steps: To modify an AWS DMS(Database Migration Service) Replication Instance's Automatic version upgrade using the AWS console, follow these steps: Sign in to the AWS Management Console. In the console, select the specific region from the region dropdown in the top right corner, for which the alert is generated. Go to the DMS console by either searching for 'DMS' in the AWS services search bar or navigating directly to the DMS service. From the navigation pane on the left, select 'Replication Instances' under the 'Migrate data' section. Select the replication instance that is reported and select 'Modify' from the 'Action' dropdown in the right corner. Under the 'Maintenance' section, choose the 'Yes' option for the 'Automatic version upgrade'. Under the 'When to apply the modifications' section, choose 'Apply immediately' or 'Apply during the next scheduled maintenance window' according to your business requirements. Click 'Save' to save the changes.
