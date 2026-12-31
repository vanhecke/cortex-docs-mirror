# AWS Certificate Manager (ACM) has certificates with Certificate Transparency Logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_CERTIFICATE
Clouds: AWS
FID: 60000121
FType: AWS Certificate Manager (ACM) has certificates with Certificate Transparency Logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-certificate-manager-acm-has-certificates-with-certificate-transparency-logging-disabled

## Description

AWS Certificate Manager (ACM) certificates lacking Certificate Transparency Logging are a significant security risk. These certificates, if misused, could enable attackers to perform man-in-the-middle attacks or issue fraudulent certificates. ACM's Certificate Transparency Logging feature logs certificate issuance to public logs. Disabling this setting prevents independent verification of certificate legitimacy, increasing the risk of compromised certificates being used undetected. Attackers could potentially obtain a rogue certificate for a domain, intercepting sensitive communications. The impact of this misconfiguration is severe, potentially leading to data breaches, credential theft, and reputational damage. Enabling Certificate Transparency Logging allows for independent validation, improving the security posture and trust in the certificates used. It provides an extra layer of defense against fraudulent certificates. To mitigate this risk, enable Certificate Transparency Logging for all ACM certificates. Regularly review and audit certificate configurations to ensure compliance.

## Remediation

Manual steps: ACM Certificate - Manual remediation steps: You cannot currently use the console to opt out of or into transparency logging. It's recommended to use the command line utility to enable transparency logging. Remediation CLI: Use the below command to list ACM certificate aws acm list-certificates Note the 'CertificateArn' of the reported ACM certificate Use the below command to ENABLE Certificate Transparency Logging aws acm update-certificate-options --certificate-arn <certificateARN> --options CertificateTransparencyLoggingPreference=ENABLED Replace with the 'CertificateArn' noted in step 2.
