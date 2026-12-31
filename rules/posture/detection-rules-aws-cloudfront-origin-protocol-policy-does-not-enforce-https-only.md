# AWS CloudFront origin protocol policy does not enforce HTTPS-only
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000176
FType: AWS CloudFront origin protocol policy does not enforce HTTPS-only
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-origin-protocol-policy-does-not-enforce-https-only

## Description

AWS CloudFront distributions configured with an origin protocol policy that permits HTTP connections are vulnerable to eavesdropping and data manipulation. This misconfiguration exposes sensitive data transmitted between the CloudFront distribution and the origin server. CloudFront's origin protocol policy determines the communication protocol (HTTP or HTTPS) between the distribution and its origin server. Allowing HTTP exposes data in transit to interception and modification by malicious actors. An attacker could intercept unencrypted data, leading to data breaches or man-in-the-middle attacks. The impact of this misconfiguration includes the exposure of sensitive data, leading to potential breaches of confidentiality and integrity. Enforcing HTTPS-only protects data in transit by encrypting all communication, thereby reducing the risk of data breaches and ensuring data confidentiality and integrity. To mitigate this risk, explicitly configure the origin protocol policy for all CloudFront distributions to require HTTPS. This ensures all communication between the CloudFront distribution and the origin server is encrypted, protecting against eavesdropping and data manipulation by untrusted actors.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Communication between CloudFront and your Custom Origin should enforce HTTPS-only traffic. Modify the CloudFront Origin's Origin Protocol Policy to HTTPS only. Go to the AWS console CloudFront dashboard. Select your distribution Id. Select the 'Origins' tab. Check the origin you want to modify then select Edit. Change the Origin Protocol Policy to 'https-only.' Select 'Yes, Edit.'
