# Salesforce Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-salesforce-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Salesforce assets (Files in User Storage, Chatter posts, Knowledge articles) containing sensitive data that are publicly exposed via public file links, public Chatter groups, or unauthenticated Knowledge channels. Public exposure increases the risk of data breaches and compliance violations.

## Response

Remediation Instructions: For Files: Files → 'Share' → delete 'Public Link' entries → set privacy to 'Privately Shared'. For Chatter: convert public groups to Private; delete/edit posts with sensitive content. For Knowledge: edit article → deselect Public/Customer/Partner channels → Save and Publish. Alternatively, restrict org-wide via Setup → Sharing Settings and Setup → Salesforce Files → General Settings.
