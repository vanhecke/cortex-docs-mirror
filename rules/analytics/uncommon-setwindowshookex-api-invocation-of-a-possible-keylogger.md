# Uncommon SetWindowsHookEx API invocation of a possible keylogger
Sev: Medium
Tactic: Credential Access (TA0006); Collection (TA0009)
Tech: Input Capture: Keylogging (T1056.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-setwindowshookex-api-invocation-of-a-possible-keylogger

## Description

A process installed a Windows desktop hook by calling the SetWindowsHookEx API function with an unpopular module. This behavior is commonly seen in keyloggers.

## Attacker's goals

Attackers can monitor keyboard events as another way for credential gathering or to collect more user data over time for espionage purposes.

## Investigative actions

Check if the process has a user interface (a visible window). Check if the process has an option to set or modify keyboard hot-keys. Check if the process is part of a remote control tool. Check if the process is a known user application that was updated recently. Check if the process is built with AutoHotkey and is known to the user.* If the process is a scripting engine or a hosting executable, check the actor process command line. Investigate the endpoint if the process writes files to disk.

## Variations (fields that differ from the rule above)

### Uncommon SetWindowsHookEx API invocation of a possible keylogger by an AI agent
