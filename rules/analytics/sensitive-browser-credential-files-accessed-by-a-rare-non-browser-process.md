# Sensitive browser credential files accessed by a rare non browser process

ID: analytics/sensitive-browser-credential-files-accessed-by-a-rare-non-browser-process
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Credentials from Web Browsers (T1555.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Sensitive browser credential files accessed by a rare non browser process.

## Goal

Achieve Credential Access by harvesting credentials from local browser storage. This facilitates Lateral Movement and Persistence across the environment to gain unauthorized control over sensitive resources and information.

## Response

Determine the legitimacy of the actor process that accessed the sensitive browser credential files. Analyze the process signature, file path, and command line arguments to verify the process's authenticity. Identify the process or user responsible for initiating the activity and assess its legitimacy.

## Variation 1: Sensitive browser credential files accessed by a rare non browser process from a commonly abused directory

Name: Sensitive browser credential files accessed by a rare non browser process from a commonly abused directory
Severity: Low
