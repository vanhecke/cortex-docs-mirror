# Apply Routing Restrictions during Delegation

ID: posture/finding-rules-apply-routing-restrictions-during-delegation
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Select to apply business process routing restrictions to delegates. When routing restrictions prevent Workday from routing a business process to a delegate, Workday routes the business process to an alternate delegate. You can select an alternate delegate when you manage delegation settings. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "EApply Routing Restrictions during Delegation" select the suitable option Click on "OK" button at the bottom
