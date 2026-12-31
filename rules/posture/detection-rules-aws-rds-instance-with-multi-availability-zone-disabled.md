# AWS RDS instance with Multi-Availability Zone disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000164
FType: AWS RDS instance with Multi-Availability Zone disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-with-multi-availability-zone-disabled

## Description

AWS RDS instances lacking Multi-Availability Zone (Multi-AZ) configuration are vulnerable to outages. Disabling Multi-AZ leaves the database instance susceptible to single points of failure within a single Availability Zone. The RDS service offers Multi-AZ as a high-availability option. Disabling this setting means data replication to a standby instance in a different Availability Zone is not active. A disruption in the primary Availability Zone will result in database unavailability, impacting application functionality and potentially leading to data loss or significant service downtime. The impact of this misconfiguration includes complete database unavailability during an Availability Zone outage. Maintaining Multi-AZ ensures high availability and resilience against regional failures. This is crucial for business continuity and minimizing service disruptions. To mitigate this risk, enable Multi-AZ for all production RDS instances. Regularly audit your RDS instances to ensure this setting remains enabled and promptly remediate any instances found with Multi-AZ disabled. Consider implementing automated monitoring and alerting to detect and respond to such misconfigurations proactively.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'Aurora abd RDS' console. In the navigation pane, choose 'Databases', and then choose the DB instance is reported. Choose 'Modify'. In 'Availability & durability' section for the 'Multi-AZ Deployment', select 'Create a standby instance' Click on 'Continue' Under 'Schedule modifications', select 'When to apply modifications' and click on 'Modify DB Instance' to save your changes.
