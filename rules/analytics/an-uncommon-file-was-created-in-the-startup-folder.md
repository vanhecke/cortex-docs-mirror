# An uncommon file was created in the startup folder

ID: analytics/an-uncommon-file-was-created-in-the-startup-folder
Severity: Informational
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An uncommon file was created in the startup folder.

## Goal

Maintain persistence on the host through automatic execution at startup.

## Response

Determine if the file was created as part of a legitimate application installation, and check other files written by the same process. Identify which program opens this file based on its extension. Check the registry at HKEY_CLASSES_ROOT[extension]\shell[action]\command to see the default application or command used to execute the file.

## Variation 1: An executable file with a non-default extension was added to the startup folder

Name: An executable file with a non-default extension was added to the startup folder
Severity: Medium
Description: An executable file with a non-default extension was added to the startup folder.

## Variation 2: An executable or script was added to the startup folder by an AI agent

Name: An executable or script was added to the startup folder by an AI agent
Severity: Low
Description: An executable or script was added to the startup folder. This may occur during a legitimate program installation but could also indicate a malicious program persisting on the system.

## Variation 3: An executable or script was added to the startup folder

Name: An executable or script was added to the startup folder
Severity: Low
Description: An executable or script was added to the startup folder. This may occur during a legitimate program installation but could also indicate a malicious program persisting on the system.

## Variation 4: A file with an uncommon extension was added to the startup folder

Name: A file with an uncommon extension was added to the startup folder
Severity: Low
Description: A file with an uncommon extension was added to the startup folder, which may happen on new program installation, but may also indicate a malicious program persisting itself.
Goal: Persistence on the host.
Response: Check if the file was set during installation process (what other files were written by the process). Check the registry at HKEY_CLASSES_ROOT.[extension]\shell[action]\command for the default application or command to execute.
MITRE: Event Triggered Execution: Change Default File Association (T1546.001), Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)

## Variation 5: A new shortcut (lnk) was added to the startup folder

Name: A new shortcut (lnk) was added to the startup folder
Severity: Low
Description: A new shortcut (lnk) file was added to the startup folder, which may happen on new program installation, but may also indicate a malicious program persisting itself.
