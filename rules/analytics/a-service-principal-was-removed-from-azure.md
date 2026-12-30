# A Service Principal was removed from Azure

ID: analytics/a-service-principal-was-removed-from-azure
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Modify Cloud Compute Infrastructure: Delete Cloud Instance (T1578.003)
Tactics: Stealth (TA0005), Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A service principal was removed from Azure. This indicates a change in access permissions and may indicate malicious activity.

## Goal

Evade defensive measures by deleting a possibly malicious service principal.

## Response

Check the Azure Active Directory audit logs for the details of the removed service principal.* Check the Azure role assignments to identify which resources were impacted by the removal of the service principal.
