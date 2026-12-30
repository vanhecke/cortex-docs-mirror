# Non-browser access to a pastebin-like site

ID: analytics/non-browser-access-to-a-pastebin-like-site
Severity: Low
Type: analytics_bioc
MITRE: Web Service (T1102)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Url Logs

Non-browser access to a pastebin-like site.

## Goal

Data exfiltration or attack tool staging.

## Response

Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated.

## Variation 1: Non-browser or an uncommon browser access to a pastebin-like site

Name: Non-browser or an uncommon browser access to a pastebin-like site
Severity: Informational
Description: Non-browser or an uncommon browser access to a pastebin-like site.
Response: Examine the host to verify that the host was not part of infiltration or data exfiltration from the organization. Verify that the host doesn't have sensitive company data that can be easily exfiltrated. Check if the process is indeed an uncommon browser or not.

## Variation 2: Non-browser access to google sheets API

Name: Non-browser access to google sheets API
Description: Non-browser access to google sheets API.

## Variation 3: Non-browser failed access to a pastebin-like site

Name: Non-browser failed access to a pastebin-like site
Description: Non-browser failed access to a pastebin-like site.

## Variation 4: Rare non-browser access to a pastebin-like site

Name: Rare non-browser access to a pastebin-like site
Severity: Medium
Description: Rare non-browser access to a pastebin-like site.
