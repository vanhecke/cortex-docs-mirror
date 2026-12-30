# Anthropic Claude Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-anthropic-claude-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Anthropic Claude projects and personal workspace conversations that contain sensitive data and are publicly exposed via public share links. Public Claude share URLs are accessible to anyone on the internet who has the link, posing a significant risk of unauthorized data exposure.

## Response

Remediation Instructions: Sign in to Claude. Open the project/conversation → 'Share' → revoke the public link ('Delete link' / 'Stop sharing'). Confirm the asset is restricted to 'You' or 'Your organization only'. Alternatively, at the org level: Settings → Organization → Sharing & privacy → disable public-link sharing.
