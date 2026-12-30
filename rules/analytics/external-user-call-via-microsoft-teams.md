# External user call via Microsoft Teams

ID: analytics/external-user-call-via-microsoft-teams
Severity: Informational
Type: analytics
MITRE: Phishing: Spearphishing Voice (T1566.004)
Tactics: Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams

An external user called a user in the organization via Microsoft Teams.

## Goal

Attackers may leverage Microsoft Teams to conduct voice phishing attacks by exploiting trusted communication channels with users inside the organization.

## Response

Confirm that the external tenant and external user are authorized to call users in the organization. Check external domain reputation. Follow further actions performed by the user who participated in the call. Verify if the user account was compromised or was a victim of a voice phishing campaign.

## Variation 1: A first seen external user with a suspicious name initiated a Microsoft Teams call

Name: A first seen external user with a suspicious name initiated a Microsoft Teams call
Severity: Medium
Description: A first seen external user with a suspicious name successfully called via Microsoft Teams a user in the organization.

## Variation 2: An external user with a suspicious name initiated a Microsoft Teams call

Name: An external user with a suspicious name initiated a Microsoft Teams call
Severity: Low
Description: An external user with a suspicious name called via Microsoft Teams a user in the organization.

## Variation 3: External user call via Microsoft Teams with suspicious characteristics

Name: External user call via Microsoft Teams with suspicious characteristics
Severity: Low
