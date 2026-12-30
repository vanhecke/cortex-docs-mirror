# First-time SharePoint site enumeration observed

ID: analytics/first-time-sharepoint-site-enumeration-observed
Severity: Low
Type: analytics_bioc
MITRE: Cloud Service Discovery (T1526), Data from Information Repositories: Sharepoint (T1213.002)
Tactics: Discovery (TA0007), Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection

A user ran a SharePoint search query that lists all the sites and sub-sites they can access. The user has not run such queries in the past 30 days. Adversaries enumerate SharePoint sites to find data to collect.

## Goal

An adversary enumerates the SharePoint sites accessible to a compromised account to find data for collection and exfiltration.

## Response

Check whether the user agent and application belong to a known integration or tool used by the organization. Check the IP address and ASN from which the search originated, and whether they are new for the user. Look for mass file access or downloads (FileAccessed / FileDownloaded) from the same session after the search. Verify the activity with the user.

## Variation 1: Suspicious SharePoint site enumeration query

Name: Suspicious SharePoint site enumeration query
Severity: Medium
Description: A user ran a SharePoint search query that lists all sites and sub-sites while excluding personal sites. This query pattern is uncommon in legitimate activity and was observed in SharePoint data theft attacks.

## Variation 2: SharePoint site enumeration from a suspicious IP address

Name: SharePoint site enumeration from a suspicious IP address
Severity: Medium
