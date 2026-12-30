# AWS DLM cross-region events are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_253
Severity: Low
Tags: cortex-cloud, appsec

As a best practice enable encryption for your AWS DLM cross-region events to improve data security without making changes to your business or applications.

## Response

resource "aws_dlm_lifecycle_policy" "pass" { description = "tf-acc-basic" execution_role_arn = aws_iam_role.example.arn policy_details { policy_type = "EVENT_BASED_POLICY" resource_types = [] target_tags = {} action { name = "tf-acc-basic" cross_region_copy { encryption_configuration { cmk_arn = aws_kms_key.test.arn encryption = true } retain_rule { interval = 15 interval_unit = "MONTHS" } } } event_source { type = "MANAGED_CWE" parameters { description_regex = "^.*Created for policy: policy-1234567890abcdef0.*$" event_type = "shareSnapshot" snapshot_owner = [data.aws_caller_identity.current.account_id] } } } }
