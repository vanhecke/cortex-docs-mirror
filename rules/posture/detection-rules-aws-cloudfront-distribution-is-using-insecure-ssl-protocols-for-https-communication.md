# AWS CloudFront distribution is using insecure SSL protocols for HTTPS communication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000175
FType: AWS CloudFront distribution is using insecure SSL protocols for HTTPS communication
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-distribution-is-using-insecure-ssl-protocols-for-https-communication

## Description

AWS CloudFront distributions configured with insecure SSL/TLS protocols (like SSLv3 or older TLS versions) pose a significant security risk. These outdated protocols are vulnerable to known exploits, allowing attackers to intercept or manipulate data transmitted to and from the distribution. CloudFront's SSL/TLS settings control the encryption protocols used for secure HTTPS connections. Using insecure protocols exposes sensitive data transmitted through the CDN, such as user credentials or personal information, to eavesdropping and man-in-the-middle attacks. This can lead to data breaches and compromise of user privacy. Failure to enforce secure ciphers results in a substantial risk of data breaches, reputational damage, and potential regulatory fines. Using modern, strong encryption protocols is crucial for protecting data confidentiality and integrity. Maintaining a strong security posture demands utilizing the most secure protocols available. To mitigate this misconfiguration, ensure all CloudFront distributions enforce the use of only secure TLS protocols (TLS 1.2 and above). Regularly review and update your CloudFront configurations to utilize the latest secure cipher suites as they are released.

## Remediation

Communication between CloudFront and your Custom Origin should enforce the use of secure ciphers. Modify the CloudFront Origin's Origin SSL Protocol to include TLSv1.0, TLSv1.1, and/or TLSv1.2. Go to the AWS console CloudFront dashboard. Select your distribution Id. Select the 'Origins' tab. Check the origin you want to modify then select Edit. Remove (uncheck) 'SSLv3' from Origin SSL Protocols. Select 'Yes, Edit.'
