# AWS Bedrock Custom model encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_BEDROCK_CUSTOM_MODEL
Clouds: AWS
FID: 60001434
FType: AWS Bedrock Custom model encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-bedrock-custom-model-encrypted-with-customer-managed-key-cmk-is-not-enabled-for-regular

## Description

AWS Bedrock custom models encrypted with Customer Managed Keys (CMKs) lacking regular rotation pose a significant security risk. Failure to rotate these keys leaves the model vulnerable to compromise if the CMK is ever exposed. AWS Bedrock utilizes CMKs within AWS KMS to encrypt custom models. Without regular key rotation, a compromised CMK grants persistent access to sensitive model data. Attackers could exploit this to steal intellectual property, gain unauthorized access, or disrupt service. The impact of this misconfiguration includes data breaches, regulatory non-compliance, and reputational damage. Regular key rotation mitigates the risk of prolonged access by a compromised key. A compromised key only provides access until the next rotation. Implement automated key rotation policies for all CMKs protecting AWS Bedrock custom models. Establish a defined rotation schedule based on risk assessment and regulatory requirements. Monitor rotation status and investigate any failures promptly.

## Remediation

The following steps are recommended to enable the automatic rotation of the KMS key used by the AWS Bedrock Custom model Sign in to the AWS Management Console and open the Amazon Bedrock console at https://console.aws.amazon.com/bedrock/. From the left navigation pane, choose 'Custom models' under 'Foundation models'. In the 'Models' tab, select the model that is reported. Under the 'Custom model encryption KMS key' section, click on the KMS key id link. 5. Under the 'Key rotation' tab on the navigated KMS key window, click on Edit and enable the Key rotation option under the 'Automatic key rotation' section. Provide the rotation period as per your business and compliance requirements in the 'Rotation period (in days)' section. Click on Save.
