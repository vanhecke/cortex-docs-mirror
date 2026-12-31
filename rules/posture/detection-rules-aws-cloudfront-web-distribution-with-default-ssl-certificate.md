# AWS CloudFront web distribution with default SSL certificate
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000247
FType: AWS CloudFront web distribution with default SSL certificate
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-web-distribution-with-default-ssl-certificate

## Description

AWS CloudFront distributions using default SSL certificates pose a significant security risk. Using the default certificate lacks granular control and exposes the distribution to potential attacks. CloudFront's default SSL certificate provides basic encryption, but it doesn't offer the flexibility and control of a custom certificate. Attackers could exploit this lack of control to intercept or manipulate data transmitted to and from the distribution. This exposes sensitive information and potentially allows unauthorized access. A misconfiguration of this nature impacts data confidentiality and integrity. Using a custom SSL certificate, managed through AWS Certificate Manager (ACM) or IAM, provides stronger encryption, enabling the use of custom domains and facilitating better monitoring of certificate lifecycle and renewals. This improves overall security posture. To remediate, replace the default SSL certificate with a custom certificate managed via ACM or IAM. Regularly review and update certificates to maintain optimal security. Enforce a policy requiring all CloudFront distributions to use custom SSL certificates.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, in which the alert is generated Navigate to CloudFront Distributions Dashboard Click on the reported distribution On the 'General' tab, Click on the 'Edit' button On 'Edit Distribution' page set 'SSL Certificate' to 'Custom SSL Certificate (example.com):', Select a certificate or type your certificate ARN in the field and other parameters as per your requirement. Click on 'Yes, Edit'
