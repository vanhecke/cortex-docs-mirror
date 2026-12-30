# Uncommon GetClipboardData API function invocation of a possible information stealer

ID: analytics/uncommon-getclipboarddata-api-function-invocation-of-a-possible-information-stealer
Severity: Informational
Type: analytics_bioc
MITRE: Clipboard Data (T1115)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An unpopular process accessed clipboard content by calling the GetClipboardData API function. This behavior may indicate potential threats such as a keylogger or a RAT.

## Goal

Attackers can monitor the clipboard as another way for credential gathering or to collect more user data over time for espionage purposes.

## Response

Check if the process has a user interface (a visible window). Check if the process is a known user application that was updated recently.
