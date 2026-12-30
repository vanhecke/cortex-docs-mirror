# An uncommon file added to startup-related Registry keys

ID: analytics/an-uncommon-file-added-to-startup-related-registry-keys
Severity: Informational
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution (T1547)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may add a file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Goal

Gain persistence using the legitimate Windows registry run key mechanism, which executes files or scripts on user login or computer boot.

## Response

Verify if the registered file is malicious. Check if the installing software is a malicious binary or script.

## Variation 1: An uncommon file added to startup-related Registry keys by an unsigned and unpopular CGO process

Name: An uncommon file added to startup-related Registry keys by an unsigned and unpopular CGO process
Severity: Low

## Variation 2: An uncommon script added to startup-related Registry keys

Name: An uncommon script added to startup-related Registry keys
Severity: Low
Description: An attacker may add a script to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Variation 3: An uncommon LOLBIN added to startup-related Registry keys

Name: An uncommon LOLBIN added to startup-related Registry keys
Severity: Low
Description: An attacker may add a LOLBIN to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.

## Variation 4: An uncommon file added to startup-related Registry keys by a remote actor

Name: An uncommon file added to startup-related Registry keys by a remote actor
Severity: Low
Description: A remote attacker may add a file to the Registry "Run Keys" or the "Winlogon\Userinit" key to cause it to be executed as the user logs in.
