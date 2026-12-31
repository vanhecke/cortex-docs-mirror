# WAF enables message lookup in Log4j2 misconfiguration detected in code
RuleID: APPSEC_AWS_192
Sev: HIGH
Cat: Public Exposure
Subcat: Ingress Controls
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-192

## Impact

Using a vulnerable version of Apache Log4j library might enable attackers to exploit a Lookup mechanism that supports making requests using special syntax in a format string which can potentially lead to a risky code execution, data leakage and more. Set your Web Application Firewall (WAF) to prevent executing such mechanism using the rule definition below. Learn more around CVE-2021-44228

## How to Fix

Resource: AWS::WAFv2::WebACL Pass: Type: AWS::WAFv2::WebACL Properties: ... Rules: - Name: AWS-AWSManagedRulesKnownBadInputsRuleSet Priority: 1 Statement: ManagedRuleGroupStatement: VendorName: AWS Name: AWSManagedRulesKnownBadInputsRuleSet OverrideAction: None: {} ...
