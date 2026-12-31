# AWS WAF Rule Group CloudWatch metrics disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_WAF_V2_RULE_GROUP
Clouds: AWS
FID: 60000915
FType: AWS WAF Rule Group CloudWatch metrics disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-waf-rule-group-cloudwatch-metrics-disabled

## Description

AWS WAF Rule Groups lacking enabled CloudWatch metrics present a significant security risk. Disabling these metrics hinders monitoring and analysis of web requests processed by the WAF. AWS WAF leverages CloudWatch metrics to track allowed and blocked requests, providing crucial insights into web ACL performance. Without these metrics, identifying suspicious activity, analyzing attack patterns, and effectively responding to security incidents becomes significantly more challenging. Attackers could exploit this lack of visibility to evade detection and compromise systems. The inability to monitor WAF activity due to disabled CloudWatch metrics leaves organizations blind to potential breaches and compromises. Real-time insights into request volume and blocked requests are essential for proactive security and incident response. Enabling CloudWatch metrics allows for immediate identification of anomalies and facilitates timely remediation. To mitigate this misconfiguration, ensure CloudWatch metrics are enabled for all AWS WAF Rule Groups. Regularly review and analyze the generated metrics to identify trends and potential threats.

## Remediation

To enable RuleGroup with CloudWatch metrics please follow below steps: Run the below command to get the ruleGroup details to be used for update aws wafv2 list-rule-groups --scope {entity} Get the ruleGroup 'Id' and 'LockToken' values for the ruleGroup to be updated from the output. Run the below command with name and 'Id' obtained from above output aws wafv2 get-rule-group --name {entity} --scope {entity} --id {entity} Get the 'Rules' block output and save it in a file for further reference from above command output Please update 'CloudWatchMetricsEnabled' field to true for every rule in the file saved from above along with providing a metric name at the 'MetricName' field Run the below command to enable CloudWatch metrics on the ruleGroup. aws wafv2 update-rule-group \n --name {entity} \n --scope {entity} \n --id {entity} \n --lock-token {entity} \n --rules file://{entity} --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName= {metricNameForRuleGroup)
