# AWS Customer Master Key (CMK) rotation is not enabled

ID: posture/detection-rules-aws-customer-master-key-cmk-rotation-is-not-enabled
Severity: Informational
Type: Detection
MITRE: T1552 (T1552) (T1552)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Customer Master Keys (CMKs) lacking enabled rotation pose a significant security risk. Failure to rotate CMKs regularly leaves organizations vulnerable to data breaches if a key is compromised. AWS KMS allows creation of CMKs to encrypt data across various services. However, static CMKs increase the risk of data exposure if a key is compromised. An attacker gaining access to an unrotated CMK could decrypt sensitive data indefinitely. The impact of this misconfiguration is the potential for unauthorized access to encrypted data. Regular CMK rotation minimizes this risk by ensuring that even if a key is compromised, only a limited amount of data remains vulnerable. This best practice enhances data security and maintains compliance with industry standards. To mitigate this risk, enable automatic CMK rotation. Configure a rotation schedule appropriate for your organization's risk tolerance. Regularly review and audit CMK rotation status to ensure the process functions correctly and that all CMKs are appropriately configured.

## Response

Manual steps: AWS KMS Key Rotation Status - Manual remediation steps: Log in to the AWS console In the console, select the specific region from region drop-down on the top right corner, for which the alert is generated Navigate to Key Management Service (KMS) Click on 'Customer managed keys' (Left Panel) Select reported KMS Customer managed key Under the 'Key Rotation' tab, Enable 'Automatically rotate this CMK every year' Click on Save
