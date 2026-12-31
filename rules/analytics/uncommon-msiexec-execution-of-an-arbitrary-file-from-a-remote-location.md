# Uncommon msiexec execution of an arbitrary file from a remote location
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Msiexec (T1218.007)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-msiexec-execution-of-an-arbitrary-file-from-a-remote-location

## Description

Msiexec is the command-line utility for the Windows Installer. Adversaries may abuse msiexec.exe to proxy execution of malicious payloads from remote locations.

## Attacker's goals

Evading security controls and executing arbitrary files from the web.

## Investigative actions

Monitor the command-line arguments of msiexec.exe, For example, the command line msiexec /i http://some_domain.com/www/executable.msi can be legitimate or malicious. Check if the the URL that is encoded in the command line is trusted. Determine if the executed DLL or MSI file is known as legitimate. Confirm whether the initiating process is legitimate and if the user running it knows of its use. Note - the MSI executable can run from other LAN locations, the alert will raise on the WAN connection.

## Variations (fields that differ from the rule above)

### Suspicious msiexec execution on an internet-facing endpoint

**Description:**
Suspicious msiexec execution of an arbitrary file from the web on an internet-facing server.
