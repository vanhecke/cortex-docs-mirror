# AWS RDS instance with copy tags to snapshots disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000165
FType: AWS RDS instance with copy tags to snapshots disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-with-copy-tags-to-snapshots-disabled

## Description

RDS instances lacking the 'copy tags to snapshots' setting enabled are vulnerable to misconfiguration, hindering effective resource management and potentially compromising security. This leaves snapshots without crucial metadata, impeding identification and access control. The AWS RDS 'copy tags to snapshots' setting automatically replicates tags from the database instance to its snapshots. Disabling this feature prevents propagation of essential metadata, such as environment, owner, or criticality levels. This lack of metadata makes it difficult to manage snapshots effectively and increases the risk of unauthorized access or accidental deletion of valuable data. Attackers could exploit this lack of tagging for data exfiltration or unauthorized resource use. The impact of this misconfiguration includes difficulties in tracking, managing, and securing RDS snapshots. Without proper tagging, identifying and controlling access to snapshots becomes significantly harder. This can lead to compliance violations, accidental deletion, or unauthorized access to sensitive data stored within the snapshots. Proper tagging enables automated access control, cost allocation, and streamlined resource management. Implement the 'copy tags to snapshots' setting on all RDS instances (excluding Aurora DB instances). Regularly audit configurations to ensure the setting remains enabled. Leverage automated tools and Cloud Security Posture Management (CSPM) solutions to monitor this setting across your environment and receive alerts on any misconfigurations.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon RDS console Choose DB Instances, and then select the reported DB instance Click on 'Modify' In 'Additional Configuration' section, In 'Backup' sub-section select the 'Copy tags to snapshots' Click on 'Continue' On the 'Summary of Modifications' panel, review the configuration changes. From 'Scheduling of Modifications' section, select whether changes to 'Apply immediately' or 'Apply during the next scheduled maintenance window'. On the confirmation page, Review the changes and Click on 'Modify DB Instance' to save your changes.
