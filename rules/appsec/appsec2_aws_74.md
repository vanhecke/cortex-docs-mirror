# AWS Load Balancers do not use strong ciphers misconfiguration detected in code

ID: appsec/appsec2_aws_74
Severity: Low
Tags: cortex-cloud, appsec

The rule is checking whether AWS Load Balancers are configured to use strong encryption ciphers for secure communication. Using weak or outdated encryption ciphers can expose data to interception or manipulation during transmission, making it easier for attackers to exploit vulnerabilities and compromise sensitive information. By ensuring that only strong ciphers are used, organizations can enhance the security of their network traffic, protect customer data, and comply with industry security standards and regulations.

## Response

To ensure that AWS Load Balancers use strong ciphers, configure the ssl_policy argument. Select a pre-defined policy that enforces the use of strong encryption methods. resource "aws_lb" "example" { ... + ssl_policy = "ELBSecurityPolicy-TLS-1-2-2017-01" ... }
