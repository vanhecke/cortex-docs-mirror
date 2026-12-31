# Known service display name with uncommon image-path
Sev: Low
Tactic: Persistence (TA0003); Execution (TA0002)
Tech: Create or Modify System Process: Windows Service (T1543.003); System Services: Service Execution (T1569.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/known-service-display-name-with-uncommon-image-path

## Description

Service created with a known display name but has an uncommon image-path.

## Attacker's goals

Run malicious code with seemingly trustworthy services.

## Investigative actions

Investigate the image path of the newly created service. Investigate the causality actor process that initiated the activity.

## Variations (fields that differ from the rule above)

### Known service display name with uncommon image-path created by an untrusted CGO
Sev: Medium

### Known Palo Alto service display name with uncommon image-path
Sev: Medium

### Known service display name with uncommon image-path in a suspicious folder
Sev: Medium
