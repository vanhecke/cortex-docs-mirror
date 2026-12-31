# First-time SharePoint site enumeration observed
Sev: Low
Tactic: Discovery (TA0007); Collection (TA0009)
Tech: Cloud Service Discovery (T1526); Data from Information Repositories: Sharepoint (T1213.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-time-sharepoint-site-enumeration-observed

## Description

A user ran a SharePoint search query that lists all the sites and sub-sites they can access. The user has not run such queries in the past 30 days. Adversaries enumerate SharePoint sites to find data to collect.

## Attacker's goals

An adversary enumerates the SharePoint sites accessible to a compromised account to find data for collection and exfiltration.

## Investigative actions

Check whether the user agent and application belong to a known integration or tool used by the organization. Check the IP address and ASN from which the search originated, and whether they are new for the user. Look for mass file access or downloads (FileAccessed / FileDownloaded) from the same session after the search. Verify the activity with the user.

## Variations (fields that differ from the rule above)

### Suspicious SharePoint site enumeration query
Sev: Medium

**Description:**
A user ran a SharePoint search query that lists all sites and sub-sites while excluding personal sites. This query pattern is uncommon in legitimate activity and was observed in SharePoint data theft attacks.

### SharePoint site enumeration from a suspicious IP address
Sev: Medium
