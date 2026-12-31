# AWS RDS database instance encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000836
FType: AWS RDS database instance encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-database-instance-encrypted-with-customer-managed-key-cmk-is-not-enabled-for-regular

## Description

Amazon RDS database instances encrypted with Customer Managed Keys (CMKs) lacking regular rotation pose a significant security risk. Failure to rotate these keys leaves sensitive data vulnerable for extended periods, increasing the risk of data breaches. Amazon RDS utilizes CMKs to encrypt data at rest. Regular CMK rotation is a crucial security control. Without rotation, a compromised CMK grants attackers persistent access to sensitive data even after the key is discovered. This prolonged exposure increases the likelihood of data exfiltration and severe compliance violations. The impact of this misconfiguration is the potential for prolonged data exposure and unauthorized access, leading to significant financial and reputational damage. Regular CMK rotation mitigates this risk by limiting the window of vulnerability associated with a compromised key. Implementing key rotation ensures that even if a key is compromised, the impact is limited to the time between rotations. To mitigate this, enforce regular rotation of CMKs for all RDS instances using customer managed keys. Configure automatic CMK rotation within the AWS console or via infrastructure-as-code tools. Establish a clear rotation schedule aligned with organizational security policies and compliance requirements. Regularly audit and monitor CMK rotation status to ensure the process remains effective.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: The following steps are recommended to enable the automatic rotation of the KMS key used by the RDS instance Log in to the AWS console. In the console, select the specific region from the region drop-down in the top right corner, for which the alert is generated. Navigate to the 'RDS' service. Select the RDS instance reported in the alert, and click on the 'Configuration' tab. Under the 'Storage' section, click on the KMS key link in 'AWS KMS key'. Under the 'Key rotation' tab on the navigated KMS key window, enable the 'Automatically rotate this CMK every year' check box. Click on Save.
