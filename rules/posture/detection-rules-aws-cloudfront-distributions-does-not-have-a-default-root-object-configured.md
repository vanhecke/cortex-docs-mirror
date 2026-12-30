# AWS CloudFront distributions does not have a default root object configured

ID: posture/detection-rules-aws-cloudfront-distributions-does-not-have-a-default-root-object-configured
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS CloudFront distributions lacking a default root object expose sensitive data. Requests to the distribution root are forwarded to the origin server, potentially revealing private content if not handled correctly. CloudFront distributions route traffic to origin servers. Without a default root object, requests to the root domain directly access the origin server. This misconfiguration exposes the origin server's directory structure and potentially sensitive data, facilitating unauthorized access and data breaches. Attackers could exploit this to enumerate files and gain access to confidential information. The impact of this misconfiguration is unauthorized access to potentially sensitive data stored at the origin server. Establishing a default root object ensures consistent and controlled responses, preventing accidental exposure of sensitive information and improving the overall security posture. Implement a default root object for all CloudFront distributions. This could be an index file (e.g., index.html) or a custom error page. Regularly review and update CloudFront configurations to maintain security best practices and prevent unintended exposure.

## Response

Manual steps: Cloudfront Distribution - Manual remediation steps: To configure a default root object for your distribution follow the steps mentioned in below URL: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html#DefaultRootObjectHowToDefine
