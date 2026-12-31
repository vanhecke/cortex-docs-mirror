# Deletion of AD CS certificate database entries
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Indicator Removal (T1070)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/deletion-of-ad-cs-certificate-database-entries

## Description

A user has deleted rows from the certificate database of an AD CS server.

## Attacker's goals

An attacker is attempting to cover their tracks after issuing certificates.

## Investigative actions

Check the user account deleting the certificate database entries and verify its activity.* Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes.* Examine recent activity from the user account, including logon patterns and privilege changes.

## Variations (fields that differ from the rule above)

### Abnormal deletion of AD CS certificate database entries
Sev: Low
