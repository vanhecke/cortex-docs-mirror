# AWS Redshift does not have require_ssl configured misconfiguration detected in code

ID: appsec/appsec_aws_105
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Redshift databases in which data connection to and from is occurring on an insecure channel. SSL connections ensures the security of the data in transit.

## Response

Resource: AWS::Redshift::ClusterParameterGroup Arguments: Properties.Parameters Type: AWS::Redshift::ClusterParameterGroup Properties: ... Parameters: + - ParameterName: "require_ssl" + ParameterValue: "true"
