# SharePoint Site Collection admin group addition
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sharepoint-site-collection-admin-group-addition

## Description

A user made an addition to the site collection administrators group in SharePoint.

## Attacker's goals

Elevate permissions and establish persistence.

## Investigative actions

Check the IP address from which the access originated. Verify the activity with the performing user. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### SharePoint site collection admin added to personal site

**Description:**
A user was added as a site collection admin to a personal site, indicating that the user has accessed the SharePoint service for the first time.

### Abnormal SharePoint Site Collection admin group addition
Sev: Low

**Description:**
A user made an addition to the site collection administrators group in SharePoint. This user has not made any SharePoint site admin additions over the past 30 days.
