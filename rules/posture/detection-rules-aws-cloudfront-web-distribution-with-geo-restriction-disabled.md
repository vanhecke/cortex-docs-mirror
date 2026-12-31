# AWS CloudFront web distribution with geo restriction disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000248
FType: AWS CloudFront web distribution with geo restriction disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-web-distribution-with-geo-restriction-disabled

## Description

AWS CloudFront web distributions lacking geo-restriction enable attackers to access content from anywhere, bypassing intended access controls. CloudFront's geo-restriction feature allows administrators to control access to content based on geographic location. Disabling this setting exposes the web distribution to unauthorized access from untrusted IP addresses globally, potentially leading to data breaches, denial-of-service attacks, or other compromises. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive data or resources. The impact of this misconfiguration is widespread exposure of web application content to malicious actors. Implementing geo-restriction aligns with the principle of least privilege, limiting access to only trusted locations and reducing the attack surface. This improves security posture by reducing the likelihood of unauthorized access and data breaches. Mitigate this misconfiguration by enabling geo-restriction on all CloudFront web distributions. Configure allowlisting or denylisting of specific countries or regions based on application needs. Regularly review and update these restrictions to ensure they remain aligned with security policies and business requirements.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, in which the alert is generated Navigate to CloudFront Distributions Dashboard Click on the reported distribution On 'Restrictions' tab, Click on the 'Edit' button On 'Edit Geo-Restrictions' page, Set 'Enable Geo-Restriction' to 'Yes' and allowlist/denylist countries as per your requirement. Click on 'Yes, Edit'
