# Unlinked GPO detected

ID: posture/detection-rules-unlinked-gpo-detected
Severity: Low
Type: Detection
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GPOs not linked to any site, domain, or organizational unit. Unlinked GPOs create unnecessary clutter and can cause unintended consequences if accidentally linked.

## Response

Review the unlinked GPO and determine if it is still needed. If it is no longer required, delete it to reduce clutter. If it serves as a template or backup, rename it clearly and document its purpose.
