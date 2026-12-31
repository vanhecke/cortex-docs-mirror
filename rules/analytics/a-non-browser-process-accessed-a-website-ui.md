# A non-browser process accessed a website UI
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Web Service (T1102)
ReqData: Palo Alto Networks Url Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-non-browser-process-accessed-a-website-ui

## Description

An uncommon network communication between a non-browser process and a website UI.

## Attacker's goals

Data exfiltration or attack tool staging.

## Investigative actions

Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated.

## Variations (fields that differ from the rule above)

### Suspicious content upload to a known text share website by Non browser process
Sev: High

**Description:**
Uncommon data upload to a known text share website through a Non-browser process.

### Uncommon data upload to a website through a Non-browser process
Sev: Low

**Description:**
Uncommon data upload to a website through a Non browser process.

### Uncommon data download from a known text share website through a Non-browser process
Sev: Medium

**Description:**
Uncommon content download from a known text share website through a Non browser process.
