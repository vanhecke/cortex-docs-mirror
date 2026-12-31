# AWS Elasticsearch uses the default security group misconfiguration detected in code
RuleID: APPSEC_AWS_248
Sev: LOW
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-248

## Impact

Using the default security group for your Elasticsearch clusters can leave your clusters vulnerable to unauthorized access and other security threats. This is because the default security group has a number of inbound and outbound rules that allow traffic from any source, which can make it easier for attackers to gain access to your clusters. By ensuring that AWS Elasticsearch does not use the default security group, you can help protect your clusters from unauthorized access and other security threats. Instead, you should create custom security groups that are tailored to your specific security needs, and use those for your Elasticsearch clusters. This can help you more effectively control access to your clusters and protect them from potential threats.
