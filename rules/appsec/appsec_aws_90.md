# DocDB TLS is disabled misconfiguration detected in code

ID: appsec/appsec_aws_90
Severity: Medium
Tags: cortex-cloud, appsec

TLS can be used to encrypt the connection between an application and a DocDB cluster. By default, encryption in transit is enabled for newly created clusters. It can optionally be disabled when the cluster is created, or at a later time. When enabled, secure connections using TLS are required to connect to the cluster.

## Response

Resource: AWS::DocDB::DBClusterParameterGroup Argument: Parameters.tls Resources: DocDBParameterGroupEnabled: Type: AWS::DocDB::DBClusterParameterGroup Properties: ... Parameters: ... - tls: "disabled" + tls: "enabled"
