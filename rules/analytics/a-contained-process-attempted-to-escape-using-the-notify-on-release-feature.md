# A contained process attempted to escape using the 'notify on release' feature

ID: analytics/a-contained-process-attempted-to-escape-using-the-notify-on-release-feature
Severity: Medium
Type: analytics
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A contained process attempted to escape the host by leveraging the Docker's 'notify on release' feature. The calling process modified relevant files that might trigger a command on the host.

## Goal

Execute arbitrary commands on the host and gain a larger foothold.

## Response

Check which commands were executed on the host afterward. Look for the root cause of the execution within the container. Examine the release_agent script content on the container.

## Variation 1: A contained process attempted to escape using the 'notify on release' feature

Description: A contained process attempted to escape the host by leveraging the Docker's 'notify on release' feature. The calling process modified relevant files that might trigger a command on the cloud host.
