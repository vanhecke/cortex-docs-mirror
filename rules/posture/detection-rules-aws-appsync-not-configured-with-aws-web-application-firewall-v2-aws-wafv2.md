# AWS AppSync not configured with AWS Web Application Firewall v2 (AWS WAFv2)

ID: posture/detection-rules-aws-appsync-not-configured-with-aws-web-application-firewall-v2-aws-wafv2
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS AppSync instances lacking AWS WAFv2 protection are susceptible to application layer attacks. This misconfiguration exposes AppSync to various threats, including SQL injection, cross-site scripting (XSS), and denial-of-service (DoS) attacks. AppSync, a managed service for building GraphQL APIs, inherently trusts all incoming requests unless explicitly protected. Without WAFv2, malicious actors can easily exploit known vulnerabilities or attempt brute-force attacks against your APIs, potentially leading to data breaches or service disruption. Untrusted IP addresses accessing unprotected AppSync endpoints pose a significant security risk. The impact of this misconfiguration can range from unauthorized data access and API abuse to complete service compromise. Implementing WAFv2 provides an essential security layer, filtering malicious traffic before it reaches your AppSync. This proactive defense mechanism significantly reduces the risk of exploitation and protects sensitive data. To mitigate this, configure AWS WAFv2 for each AppSync. Create a web ACL with appropriate rules to block suspicious traffic, such as requests from untrusted IP addresses or those containing malicious patterns. Regularly review and update WAFv2 rules to adapt to evolving threats. Ensure that all AppSync are protected by a WAFv2 web ACL.

## Response

Manual steps: AWS Appsync Graphql Api - Manual remediation steps: To configure AppSync with AWS WAF, follow the below URL: https://docs.aws.amazon.com/appsync/latest/devguide/WAF-Integration.html
