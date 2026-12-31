# AWS RDS instance delete protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000593
FType: AWS RDS instance delete protection is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-delete-protection-is-disabled

## Description

RDS instances lacking delete protection are susceptible to accidental or malicious deletion, leading to significant data loss and service disruption. The AWS RDS delete protection setting, when disabled, allows anyone with sufficient permissions to delete an instance permanently. This bypasses any recovery mechanisms and results in immediate data unavailability. The service, Amazon RDS, offers a critical security setting: delete protection. Disabling this setting removes a crucial safeguard against accidental or malicious deletion of RDS instances. Attackers could exploit this misconfiguration to delete critical databases, causing data breaches and business disruption. Data loss from such an action can be catastrophic, depending on the nature of the data stored. The impact of this misconfiguration is irreversible data loss and potential service outage. Data recovery becomes extremely difficult, if not impossible, leading to significant financial and reputational damage. Enabling delete protection provides a critical layer of defense against accidental or malicious deletions, ensuring data persistence and service availability. To mitigate this risk, ensure 'delete protection' is enabled for all production RDS instances. Regularly review and audit RDS configurations to identify instances without this protection. Implement strong access controls using 'IAM roles' and 'policies' to limit who can modify this setting.

## Remediation

Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'Aurora abd RDS' console. In the navigation pane, choose 'Databases', and then choose the DB instance is reported. Choose 'Modify'. Expand to 'Additional configuration', Check the box 'Enable deletion protection' for Deletion protection. Click on 'Continue' Under 'Schedule modifications', select 'When to apply modifications' and click on 'Modify DB Instance' to save your changes.
