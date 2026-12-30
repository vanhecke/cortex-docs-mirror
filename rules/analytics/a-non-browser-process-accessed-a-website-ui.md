# A non-browser process accessed a website UI

ID: analytics/a-non-browser-process-accessed-a-website-ui
Severity: Informational
Type: analytics_bioc
MITRE: Web Service (T1102)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Url Logs

An uncommon network communication between a non-browser process and a website UI.

## Goal

Data exfiltration or attack tool staging.

## Response

Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated.

## Variation 1: Suspicious content upload to a known text share website by Non browser process

Name: Suspicious content upload to a known text share website by Non browser process
Severity: High
Description: Uncommon data upload to a known text share website through a Non-browser process.

## Variation 2: Uncommon data upload to a website through a Non-browser process

Name: Uncommon data upload to a website through a Non-browser process
Severity: Low
Description: Uncommon data upload to a website through a Non browser process.

## Variation 3: Uncommon data download from a known text share website through a Non-browser process

Name: Uncommon data download from a known text share website through a Non-browser process
Severity: Medium
Description: Uncommon content download from a known text share website through a Non browser process.
