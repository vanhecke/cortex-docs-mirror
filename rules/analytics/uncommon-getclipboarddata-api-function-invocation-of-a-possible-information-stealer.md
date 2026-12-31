# Uncommon GetClipboardData API function invocation of a possible information stealer
Sev: Informational
Tactic: Collection (TA0009)
Tech: Clipboard Data (T1115)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-getclipboarddata-api-function-invocation-of-a-possible-information-stealer

## Description

An unpopular process accessed clipboard content by calling the GetClipboardData API function. This behavior may indicate potential threats such as a keylogger or a RAT.

## Attacker's goals

Attackers can monitor the clipboard as another way for credential gathering or to collect more user data over time for espionage purposes.

## Investigative actions

Check if the process has a user interface (a visible window). Check if the process is a known user application that was updated recently.
