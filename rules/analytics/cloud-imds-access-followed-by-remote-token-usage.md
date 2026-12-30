# Cloud IMDS access followed by remote token usage

ID: analytics/cloud-imds-access-followed-by-remote-token-usage
Severity: Medium
Type: analytics
MITRE: Exploit Public-Facing Application (T1190), Unsecured Credentials (T1552)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: AWS Audit Log, XDR Agent
Modules: Cloud

A request was made to the cloud Instance Metadata Service (IMDS) followed by a remote usage of EC2 role token.

## Goal

Gain unauthorized access by leveraging valid cloud credentials.

## Response

Identify the process that accessed the IMDS on the cloud instance. Examine the AWS API calls made by the stolen token, focusing on unusual or sensitive actions. Assess the role's permissions and rotate credentials if compromise is confirmed.
