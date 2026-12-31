# Uncommon file access over WebDAV
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-file-access-over-webdav

## Description

Uncommon file access over WebDAV.

## Attacker's goals

Threat actors may use the WebDAV to blend in existing network traffic.

## Investigative actions

Investigate the process {actor_process_image_name} which tried to access the remote file. Investigate the remote host {webdav_dst_from_file_event}.

## Variations (fields that differ from the rule above)

### High-risk file read over WebDAV by a LOLBIN process
Sev: High

**Description:**
High-risk file read over WebDAV by a LOLBIN process.
