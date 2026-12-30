# Salesforce Asset Contains Sensitive Data that is Shared Externally

ID: posture/detection-rules-salesforce-asset-contains-sensitive-data-that-is-shared-externally
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Salesforce assets (Files in User Storage, Chatter posts, Knowledge articles) containing sensitive data that are shared with external community/portal users or via external channels. Organizations should restrict external visibility on these surfaces.

## Response

Remediation Instructions: For Files: 'Share' → remove external users and delete public links. For Chatter: remove external members; disable 'Allow Customers'; delete/edit sensitive posts. For Knowledge: deselect Customer/Partner/Public KB channels. Alternatively, restrict org-wide via Setup → Sharing Settings (External OWDs → Private).
