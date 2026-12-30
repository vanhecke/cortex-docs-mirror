# Known service display name with uncommon image-path

ID: analytics/known-service-display-name-with-uncommon-image-path
Severity: Low
Type: analytics_bioc
MITRE: Create or Modify System Process: Windows Service (T1543.003), System Services: Service Execution (T1569.002)
Tactics: Persistence (TA0003), Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Malicious Service Analytics

Service created with a known display name but has an uncommon image-path.

## Goal

Run malicious code with seemingly trustworthy services.

## Response

Investigate the image path of the newly created service. Investigate the causality actor process that initiated the activity.

## Variation 1: Known service display name with uncommon image-path created by an untrusted CGO

Name: Known service display name with uncommon image-path created by an untrusted CGO
Severity: Medium

## Variation 2: Known Palo Alto service display name with uncommon image-path

Name: Known Palo Alto service display name with uncommon image-path
Severity: Medium

## Variation 3: Known service display name with uncommon image-path in a suspicious folder

Name: Known service display name with uncommon image-path in a suspicious folder
Severity: Medium
