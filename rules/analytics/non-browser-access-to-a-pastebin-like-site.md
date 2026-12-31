# Non-browser access to a pastebin-like site
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Web Service (T1102)
ReqData: Palo Alto Networks Url Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/non-browser-access-to-a-pastebin-like-site

## Description

Non-browser access to a pastebin-like site.

## Attacker's goals

Data exfiltration or attack tool staging.

## Investigative actions

Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated.

## Variations (fields that differ from the rule above)

### Non-browser or an uncommon browser access to a pastebin-like site
Sev: Informational

**Description:**
Non-browser or an uncommon browser access to a pastebin-like site.

**Investigative actions:**
Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated. Check if the process is indeed an uncommon browser or not.

### Non-browser access to google sheets API

**Description:**
Non-browser access to google sheets API.

### Non-browser failed access to a pastebin-like site

**Description:**
Non-browser failed access to a pastebin-like site.

### Rare non-browser access to a pastebin-like site
Sev: Medium

**Description:**
Rare non-browser access to a pastebin-like site.
