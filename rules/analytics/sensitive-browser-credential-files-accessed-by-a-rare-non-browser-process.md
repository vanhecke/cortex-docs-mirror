# Sensitive browser credential files accessed by a rare non browser process
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Credentials from Web Browsers (T1555.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sensitive-browser-credential-files-accessed-by-a-rare-non-browser-process

## Description

Sensitive browser credential files accessed by a rare non browser process.

## Attacker's goals

Achieve Credential Access by harvesting credentials from local browser storage. This facilitates Lateral Movement and Persistence across the environment to gain unauthorized control over sensitive resources and information.

## Investigative actions

Determine the legitimacy of the actor process that accessed the sensitive browser credential files. Analyze the process signature, file path, and command line arguments to verify the process's authenticity. Identify the process or user responsible for initiating the activity and assess its legitimacy.

## Variations (fields that differ from the rule above)

### Sensitive browser credential files accessed by a rare non browser process from a commonly abused directory
Sev: Low
