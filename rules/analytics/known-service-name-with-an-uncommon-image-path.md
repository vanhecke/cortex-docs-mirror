# Known service name with an uncommon image-path
Sev: Low
Tactic: Persistence (TA0003); Execution (TA0002)
Tech: Create or Modify System Process: Windows Service (T1543.003); System Services: Service Execution (T1569.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/known-service-name-with-an-uncommon-image-path

## Description

A Service with a known service name has an uncommon image-path.

## Attacker's goals

Run malicious code within seemingly trustworthy services.

## Investigative actions

Investigate the image-path of the newly created service. Investigate the causality actor process that initiated the activity.

## Variations (fields that differ from the rule above)

### Known Palo Alto service name with an uncommon image-path
Sev: Medium

### Known service name with an uncommon image-path in a suspicious folder
Sev: Medium
