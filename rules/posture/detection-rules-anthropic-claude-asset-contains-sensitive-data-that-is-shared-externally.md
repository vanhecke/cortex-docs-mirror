# Anthropic Claude Asset Contains Sensitive Data that is Shared Externally

ID: posture/detection-rules-anthropic-claude-asset-contains-sensitive-data-that-is-shared-externally
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Anthropic Claude projects and personal workspace conversations containing sensitive data that are accessible to users outside the organization, either via external member invitations or shared links distributed externally.

## Response

Remediation Instructions: Sign in to Claude. For projects: 'Share' → remove external-domain members and delete external share links. For personal-workspace conversations: 'Share' → 'Delete link'. Alternatively, at the org level: Settings → Organization → remove external members; Sharing & privacy → restrict to org-only and disable external invitations.
