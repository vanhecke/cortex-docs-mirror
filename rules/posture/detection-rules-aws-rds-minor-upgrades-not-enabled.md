# AWS RDS minor upgrades not enabled

ID: posture/detection-rules-aws-rds-minor-upgrades-not-enabled
Severity: Low
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Amazon RDS instances lacking enabled automatic minor upgrades present a significant security risk. Failing to enable this feature leaves databases vulnerable to known exploits and security flaws addressed in subsequent minor releases. Amazon RDS offers automatic minor upgrades for database engines. Disabling this setting prevents the database from automatically patching critical security vulnerabilities. Attackers could exploit these unpatched vulnerabilities to gain unauthorized access, leading to data breaches, service disruptions, and potential regulatory non-compliance. The impact of this misconfiguration includes increased exposure to exploits and vulnerabilities, potentially resulting in data loss, system compromise, and reputational damage. Enabling automatic minor upgrades ensures that RDS instances are always running the most secure version of the database engine, minimizing the risk of successful attacks. To remediate this misconfiguration, enable automatic minor upgrades for all Amazon RDS instances. Regularly review and update the database engine versions to benefit from the latest security patches and performance improvements. Proactively monitor for any failed upgrades and address them promptly.

## Response

Manual steps: RDS Database Instance - Manual remediation steps: Enable RDS auto minor version upgrades. Go to the AWS console RDS dashboard. In the navigation pane, choose Instances. Select the database instance you wish to configure. From the 'Instance actions' menu, select Modify. Under the Maintenance section, choose Yes for Auto minor version upgrade. Select Continue and then Modify DB Instance.
