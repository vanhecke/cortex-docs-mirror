# Payroll Web Services - Do Not Allow Add/Update for Worker as Self

ID: posture/finding-rules-payroll-web-services-do-not-allow-add-update-for-worker-as-self
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevents workers from uploading payroll input for themselves when they run Enterprise Interface Builder (EIB) integrations using any of these web services: 1.Import Payroll Input. Import Payroll Off-Cycle Payment. 3.Put Payroll Off-cycle Payment. 4.Submit Payroll Input. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Payroll". Go to "Payroll Web Services - Do Not Allow Add/Update for Worker as Self" select the suitable option Click on "OK" button at the bottom
