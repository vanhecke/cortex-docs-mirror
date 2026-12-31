# New Shared User Account
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Hours
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/new-shared-user-account

## Description

A user account has been seen active on multiple hosts. Shared accounts are often considered 'bad practice' and may present multiple security risks to the organization.

## Attacker's goals

Gaining access to a shared account and multiple hosts and systems throughout the organization.

## Investigative actions

Ensure that the shared account is legitimate and has a justified role in the organization.
