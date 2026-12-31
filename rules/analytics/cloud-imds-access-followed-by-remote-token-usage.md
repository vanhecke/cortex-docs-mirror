# Cloud IMDS access followed by remote token usage
Sev: Medium
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Exploit Public-Facing Application (T1190); Unsecured Credentials (T1552)
ReqData: AWS Audit Log; XDR Agent
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/cloud-imds-access-followed-by-remote-token-usage

## Description

A request was made to the cloud Instance Metadata Service (IMDS) followed by a remote usage of EC2 role token.

## Attacker's goals

Gain unauthorized access by leveraging valid cloud credentials.

## Investigative actions

Identify the process that accessed the IMDS on the cloud instance. Examine the AWS API calls made by the stolen token, focusing on unusual or sensitive actions. Assess the role's permissions and rotate credentials if compromise is confirmed.
