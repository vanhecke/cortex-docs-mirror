# External user call via Microsoft Teams
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Phishing: Spearphishing Voice (T1566.004)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Microsoft Teams
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-user-call-via-microsoft-teams

## Description

An external user called a user in the organization via Microsoft Teams.

## Attacker's goals

Attackers may leverage Microsoft Teams to conduct voice phishing attacks by exploiting trusted communication channels with users inside the organization.

## Investigative actions

Confirm that the external tenant and external user are authorized to call users in the organization. Check external domain reputation. Follow further actions performed by the user who participated in the call. Verify if the user account was compromised or was a victim of a voice phishing campaign.

## Variations (fields that differ from the rule above)

### A first seen external user with a suspicious name initiated a Microsoft Teams call
Sev: Medium

**Description:**
A first seen external user with a suspicious name successfully called via Microsoft Teams a user in the organization.

### An external user with a suspicious name initiated a Microsoft Teams call
Sev: Low

**Description:**
An external user with a suspicious name called via Microsoft Teams a user in the organization.

### External user call via Microsoft Teams with suspicious characteristics
Sev: Low
