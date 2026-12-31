# New application activity in Salesforce
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/new-application-activity-in-salesforce

## Description

An application that hasn't been seen in the past 30 days performed an action in Salesforce.

## Attacker's goals

Adversaries may register or authorize a new OAuth application to obtain persistent, delegated access to a compromised user's SaaS data without repeatedly using stolen credentials.

## Investigative actions

Verify whether the application is legitimate and was authorized for a business purpose. Review the permissions granted to the application. Correlate with sign-in events to verify the identity of the user who authorized the application. Check whether the same user recently authorized other rarely-seen applications.

## Variations (fields that differ from the rule above)

### New application activity in Salesforce with suspicious characteristics
Sev: Low

**Description:**
An application that hasn't been seen in the past 30 days performed an action in Salesforce alongside other suspicious characteristics.
