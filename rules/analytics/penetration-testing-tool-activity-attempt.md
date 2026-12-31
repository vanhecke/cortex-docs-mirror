# Penetration testing tool activity attempt
Sev: Informational
Tactic: Execution (TA0002)
Tech: Serverless Execution (T1648)
ReqData: Office 365 Audit
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/penetration-testing-tool-activity-attempt

## Description

A SaaS API was invoked by a penetration testing tool.

## Attacker's goals

Usage of known tools and frameworks.

## Investigative actions

Check if there is an active PT test ongoing.

## Variations (fields that differ from the rule above)

### Penetration testing tool activity attempt
Sev: Medium

**Description:**
A SaaS API was successfully invoked by a penetration testing tool.
