# AWS KMS Customer Managed Key (CMK) is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
FID: 60000730
FType: AWS KMS Customer Managed Key (CMK) is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kms-customer-managed-key-cmk-is-disabled

## Description

AWS KMS Customer Managed Keys (CMKs) in a disabled state present a significant security risk. A disabled CMK renders any associated cryptographic operations-encryption and decryption-impossible. The AWS KMS service manages encryption keys. Disabling a CMK prevents applications from accessing encrypted data, leading to application downtime and potential data loss. Attackers could exploit this misconfiguration to hinder business operations or gain unauthorized access if data remains accessible via other means. The impact of a disabled CMK includes service disruption, data unavailability, and potential data breaches depending on the data's sensitivity and access controls. Enabling all CMKs in use ensures operational continuity and data protection, mitigating risks associated with data access and application functionality. To remediate, ensure all actively used CMKs are enabled. Regularly review CMK status and disable unused keys promptly. This proactive approach minimizes operational disruption and enhances data security.

## Remediation

Manual steps: AWS KMS Key Rotation Status - Manual remediation steps: To enable the AWS KMS customer managed keys. Sign in to the AWS Management Console and open the AWS Key Management Service (AWS KMS) console at https://console.aws.amazon.com/kms. To change the AWS Region that the reported resource is presented in, use the Region selector in the upper-right corner of the page. In the navigation pane, choose 'Customer-managed keys'. Select the reported CMK and click on the dropdown 'Key Actions'. Choose the 'Enable' option.
