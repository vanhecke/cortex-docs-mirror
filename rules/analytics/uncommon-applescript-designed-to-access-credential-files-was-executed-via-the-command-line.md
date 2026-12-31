# Uncommon AppleScript designed to access credential files was executed via the command line
Sev: Medium
Tactic: Execution (TA0002); Credential Access (TA0006)
Tech: Command and Scripting Interpreter: AppleScript (T1059.002); Credentials from Password Stores (T1555)
ReqData: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line

## Description

The AppleScript interpreter was executed with a script designed to access credential files such as keychains or SSH keys.

## Attacker's goals

Access stored credentials such as keychains and SSH keys for lateral movement or unauthorized access.

## Investigative actions

Identify which credential files were targeted (keychain, SSH authorized_keys, etc.). Check if credentials or authentication tokens were extracted. Verify the legitimacy of the file access attempt and whether it aligns with the user's normal activity. Examine child processes for signs of data exfiltration.
