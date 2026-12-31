# AWS Private CA root certificate authority is enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_PCA_CERTIFICATE_AUTHORITY
Clouds: AWS
FID: 60000977
FType: AWS Private CA root certificate authority is enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-private-ca-root-certificate-authority-is-enabled

## Description

AWS Private Certificate Authority (CA) root certificate authorities enabled represent a significant security risk. Leaving a root CA enabled unnecessarily increases the attack surface, potentially leading to unauthorized certificate issuance and compromise of internal resources. The AWS Private CA service allows creation of root CAs to issue certificates for internal resources. Keeping the root CA enabled constantly increases the chance of compromise. An attacker gaining access could create illegitimate certificates, enabling them to impersonate trusted entities and access sensitive systems. This misconfiguration exposes internal resources to man-in-the-middle attacks and data breaches. If compromised, an enabled root CA could result in widespread disruption and data loss. Maintaining a disabled root CA minimizes risk by limiting access and control over certificate issuance, enhancing the security posture. Only enabling the root CA for specific, controlled certificate issuance tasks is crucial. To mitigate this risk, disable the root CA unless actively issuing certificates for intermediate CAs. Implement strong access controls and logging for the AWS Private CA. Regularly review and audit certificate issuance activities to detect any anomalies. Consider using a dedicated, least-privileged IAM role for managing the Private CA.

## Remediation

Manual steps: ACM PCA Certificate Authority - Manual remediation steps: To update the status of the Private CA root certificate authority: Sign in to your AWS account and open the AWS Private CA console On the 'Private certificate authorities' page, choose the reported private CA On the 'Actions' menu, choose 'Disable' to disable the private CA.
