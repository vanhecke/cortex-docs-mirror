# Slack Asset Contains Sensitive Data that is Shared Externally

ID: posture/detection-rules-slack-asset-contains-sensitive-data-that-is-shared-externally
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Slack channels and direct/group conversations that contain sensitive data and are shared with users outside the organization via Slack Connect, guest accounts, or external file links. External sharing of sensitive content increases the risk of unauthorized access, data breaches, and compliance violations. Organizations should restrict Slack Connect and guest access to approved parties and disable public file sharing.

## Response

Remediation Instructions: Channels: Channel details → Settings → stop sharing with external organizations; Members → remove external users and guests. Direct/group messages: remove external participants or disconnect the Slack Connect DM. Files: revoke public file links. Redact or delete the sensitive content and rotate exposed secrets.
