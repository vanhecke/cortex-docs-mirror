# An uncommon file added to startup-related Registry keys
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution (T1547)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-file-added-to-startup-related-registry-keys

## Description

An attacker may add a file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Attacker's goals

Gain persistence using the legitimate Windows registry run key mechanism, which executes files or scripts on user login or computer boot.

## Investigative actions

Verify if the registered file is malicious. Check if the installing software is a malicious binary or script.

## Variations (fields that differ from the rule above)

### An uncommon file added to startup-related Registry keys by an unsigned and unpopular CGO process
Sev: Low

### An uncommon script added to startup-related Registry keys
Sev: Low

**Description:**
An attacker may add a script to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

### An uncommon LOLBIN added to startup-related Registry keys
Sev: Low

**Description:**
An attacker may add a LOLBIN to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

### An uncommon file added to startup-related Registry keys by a remote actor
Sev: Low

**Description:**
A remote attacker may add a file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.
