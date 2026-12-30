# AWS ACM Certificate with wildcard domain name misconfiguration detected in code

ID: appsec/appsec2_aws_71
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether an AWS ACM (AWS Certificate Manager) certificate's domain name contains wildcard entries. Wildcards in domain names (for example, *.example.com) can be problematic because they allow the certificate to secure every subdomain under a given domain. While convenient, this poses a significant security risk; if any subdomain gets compromised, the same certificate could potentially be exploited to conduct attacks across all other subdomains. Avoiding wildcard certificates adds a layer of security by ensuring that each subdomain has its own distinct certificate, thereby isolating risks.

## Response

Resource: AWS::CertificateManager::Certificate Arguments: SubjectAlternativeNames In this example, an AWS ACM certificate is configured with specific subdomains listed in the SubjectAlternativeNames attribute, rather than using a wildcard domain. ExamplePass2Certificate: Type: "AWS::CertificateManager::Certificate" Properties: DomainName: "example.com" ValidationMethod: "DNS" SubjectAlternativeNames: - - "*.example.com" - "blog.example.com" - "api.example.com"
