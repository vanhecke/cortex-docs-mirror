# AWS CloudFront web distribution using insecure TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000245
FType: AWS CloudFront web distribution using insecure TLS version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-web-distribution-using-insecure-tls-version

## Description

CloudFront web distributions configured with insecure TLS versions expose sensitive data to interception and compromise. Using outdated TLS protocols like SSL or TLSv1.0/1.1 leaves the distribution vulnerable to well-known attacks such as POODLE and BEAST. CloudFront's security policy settings control the TLS versions allowed for communication. Failing to enforce strong TLS versions allows attackers to intercept data transmitted between viewers and the distribution, potentially leading to data breaches, credential theft, and session hijacking. This is particularly critical for applications handling sensitive information. The impact of this misconfiguration is significant, ranging from data breaches and financial losses to reputational damage and regulatory fines. Enforcing strong TLS versions ensures only secure protocols are used, preventing attackers from exploiting known vulnerabilities in older versions. Maintaining up-to-date security protocols is crucial for data protection and compliance. To mitigate this risk, explicitly configure your CloudFront distribution's security policy to require at least TLSv1.2 or a later, more secure version. Regularly review and update your security policies to incorporate the latest TLS recommendations, and ensure that all associated certificates are also appropriately configured.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign in to the AWS console Navigate to CloudFront Distributions Dashboard Click on the reported distribution On 'General' tab, Click on 'Edit' button under 'Settings' On 'Edit Distribution' page, Set 'Security Policy' to TLSv1.2_2021 Click on 'Save changes'
