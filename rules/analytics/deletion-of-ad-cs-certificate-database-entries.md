# Deletion of AD CS certificate database entries

ID: analytics/deletion-of-ad-cs-certificate-database-entries
Severity: Informational
Type: analytics_bioc
MITRE: Indicator Removal (T1070)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A user has deleted rows from the certificate database of an AD CS server.

## Goal

An attacker is attempting to cover their tracks after issuing certificates.

## Response

Check the user account deleting the certificate database entries and verify its activity.* Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes.* Examine recent activity from the user account, including logon patterns and privilege changes.

## Variation 1: Abnormal deletion of AD CS certificate database entries

Name: Abnormal deletion of AD CS certificate database entries
Severity: Low
