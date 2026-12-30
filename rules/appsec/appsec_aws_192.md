# WAF enables message lookup in Log4j2 misconfiguration detected in code

ID: appsec/appsec_aws_192
Severity: High
Tags: cortex-cloud, appsec

Using a vulnerable version of Apache Log4j library might enable attackers to exploit a Lookup mechanism that supports making requests using special syntax in a format string which can potentially lead to a risky code execution, data leakage and more. Set your Web Application Firewall (WAF) to prevent executing such mechanism using the rule definition below. Learn more around CVE-2021-44228

## Response

Resource: AWS::WAFv2::WebACL Pass: Type: AWS::WAFv2::WebACL Properties: ... Rules: - Name: AWS-AWSManagedRulesKnownBadInputsRuleSet Priority: 1 Statement: ManagedRuleGroupStatement: VendorName: AWS Name: AWSManagedRulesKnownBadInputsRuleSet OverrideAction: None: {} ...
