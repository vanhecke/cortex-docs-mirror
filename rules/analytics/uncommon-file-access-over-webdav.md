# Uncommon file access over WebDAV

ID: analytics/uncommon-file-access-over-webdav
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Uncommon file access over WebDAV.

## Goal

Threat actors may use the WebDAV to blend in existing network traffic.

## Response

Investigate the process {actor_process_image_name} which tried to access the remote file. Investigate the remote host {webdav_dst_from_file_event}.

## Variation 1: High-risk file read over WebDAV by a LOLBIN process

Name: High-risk file read over WebDAV by a LOLBIN process
Severity: High
Description: High-risk file read over WebDAV by a LOLBIN process.
