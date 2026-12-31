# An uncommon file was created in the startup folder
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/an-uncommon-file-was-created-in-the-startup-folder

## Description

An uncommon file was created in the startup folder.

## Attacker's goals

Maintain persistence on the host through automatic execution at startup.

## Investigative actions

Determine if the file was created as part of a legitimate application installation, and check other files written by the same process. Identify which program opens this file based on its extension. Check the registry at HKEY_CLASSES_ROOT[extension]\shell[action]\command to see the default application or command used to execute the file.

## Variations (fields that differ from the rule above)

### An executable file with a non-default extension was added to the startup folder
Sev: Medium

**Description:**
An executable file with a non-default extension was added to the startup folder.

### An executable or script was added to the startup folder by an AI agent
Sev: Low

**Description:**
An executable or script was added to the startup folder. This may occur during a legitimate program installation but could also indicate a malicious program persisting on the system.

### An executable or script was added to the startup folder
Sev: Low

**Description:**
An executable or script was added to the startup folder. This may occur during a legitimate program installation but could also indicate a malicious program persisting on the system.

### A file with an uncommon extension was added to the startup folder
Sev: Low
Tech: Event Triggered Execution: Change Default File Association (T1546.001); Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder (T1547.001)

**Description:**
A file with an uncommon extension was added to the startup folder, which may happen on new program installation, but may also indicate a malicious program persisting itself.

**Attacker's goals:**
Persistence on the host.

**Investigative actions:**
Check if the file was set during installation process (what other files were written by the process). Check the registry at HKEY_CLASSES_ROOT.[extension]\shell[action]\command for the default application or command to execute.

### A new shortcut (lnk) was added to the startup folder
Sev: Low

**Description:**
A new shortcut (lnk) file was added to the startup folder, which may happen on new program installation, but may also indicate a malicious program persisting itself.
