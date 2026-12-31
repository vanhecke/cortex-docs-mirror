# AWS CloudFront viewer protocol policy is not configured with HTTPS
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000174
FType: AWS CloudFront viewer protocol policy is not configured with HTTPS
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-viewer-protocol-policy-is-not-configured-with-https

## Description

CloudFront distributions lacking HTTPS viewer protocol policies expose sensitive data transmitted to and from your web applications. This misconfiguration allows attackers to intercept unencrypted data. CloudFront's viewer protocol policy determines how viewers connect to your distribution. Setting it to HTTPS ensures all connections use HTTPS, encrypting data in transit. Failure to enforce HTTPS leaves data vulnerable to eavesdropping, man-in-the-middle attacks, and data breaches, potentially exposing sensitive user information and compromising application integrity. The impact of this misconfiguration is the exposure of sensitive data to unauthorized access, leading to data breaches, loss of user trust, and regulatory non-compliance. Enforcing HTTPS protects against these threats and ensures data confidentiality and integrity. To mitigate this, explicitly configure the viewer protocol policy to HTTPS for all CloudFront distributions. Regularly review and update these settings, ensuring that only HTTPS connections are allowed. Utilize monitoring tools to detect and alert on any deviation from this policy.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Configure CloudFront to require HTTPS between viewers and CloudFront. Go to the AWS console CloudFront dashboard. Select your distribution Id. Select the 'Behaviors' tab. Check the behavior you want to modify then select Edit. Choose 'HTTPS Only' or 'Redirect HTTP to HTTPS' for Viewer Protocol Policy. Select 'Yes, Edit.'
