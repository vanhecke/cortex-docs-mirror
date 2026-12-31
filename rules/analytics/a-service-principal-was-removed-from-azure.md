# A Service Principal was removed from Azure
Sev: Informational
Tactic: Stealth (TA0005); Defense Impairment (TA0112)
Tech: Masquerading (T1036); Modify Cloud Compute Infrastructure: Delete Cloud Instance (T1578.003)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-service-principal-was-removed-from-azure

## Description

A service principal was removed from Azure. This indicates a change in access permissions and may indicate malicious activity.

## Attacker's goals

Evade defensive measures by deleting a possibly malicious service principal.

## Investigative actions

Check the Azure Active Directory audit logs for the details of the removed service principal.* Check the Azure role assignments to identify which resources were impacted by the removal of the service principal.
