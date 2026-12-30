# Uncommon AppleScript designed to access credential files was executed via the command line

ID: analytics/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line
Severity: Medium
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AppleScript (T1059.002), Credentials from Password Stores (T1555)
Tactics: Execution (TA0002), Credential Access (TA0006)
Data sources: XDR Agent
Tags: AppleScript Analytics, Sensitive Information Stealing Analytics

The AppleScript interpreter was executed with a script designed to access credential files such as keychains or SSH keys.

## Goal

Access stored credentials such as keychains and SSH keys for lateral movement or unauthorized access.

## Response

Identify which credential files were targeted (keychain, SSH authorized_keys, etc.). Check if credentials or authentication tokens were extracted. Verify the legitimacy of the file access attempt and whether it aligns with the user's normal activity. Examine child processes for signs of data exfiltration.
