# AWS Certificate Manager (ACM) RSA certificate key length less than 2048
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_CERTIFICATE
Clouds: AWS
FID: 60000880
FType: AWS Certificate Manager (ACM) RSA certificate key length less than 2048
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-certificate-manager-acm-rsa-certificate-key-length-less-than-2048

## Description

Weak RSA key lengths in AWS Certificate Manager (ACM) certificates pose a significant security risk. Using RSA keys shorter than 2048 bits makes certificates vulnerable to cryptographic attacks. AWS Certificate Manager manages SSL/TLS certificates, including RSA certificates which secure network communications. Shorter key lengths are susceptible to brute-force attacks and factorization, potentially allowing attackers to decrypt sensitive data transmitted using these certificates. This compromises confidentiality and integrity of data exchanged over secured channels. The impact of this misconfiguration is data breaches, unauthorized access, and reputational damage. Maintaining a minimum key length of 2048 bits ensures adequate cryptographic strength against current and foreseeable attacks, protecting sensitive data and maintaining system integrity. To mitigate this, ensure all RSA certificates imported into ACM have a key length of at least 2048 bits. Regularly review and update certificates, replacing those with inadequate key lengths. Implement automated checks to detect and alert on certificates with weak key lengths before deployment.

## Remediation

Manual steps: ACM Certificate - Manual remediation steps: Note: You can't change the key length after importing a certificate. Instead, you must delete certificates with a key length smaller than 2,048 bits, and then the new RSA certificate should be imported with the desired key length. To import the new certificate, Please refer to the below url https://docs.aws.amazon.com/acm/latest/userguide/import-certificate-api-cli.html#import-certificate-api To delete the reported ACM RSA certificate, Please refer to the below url https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-delete.html
