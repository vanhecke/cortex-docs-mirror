# A contained process attempted to escape using the 'notify on release' feature
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-contained-process-attempted-to-escape-using-the-notify-on-release-feature

## Description

A contained process attempted to escape the host by leveraging the Docker's 'notify on release' feature. The calling process modified relevant files that might trigger a command on the host.

## Attacker's goals

Execute arbitrary commands on the host and gain a larger foothold.

## Investigative actions

Check which commands were executed on the host afterward. Look for the root cause of the execution within the container. Examine the release_agent script content on the container.

## Variations (fields that differ from the rule above)

### A contained process attempted to escape using the 'notify on release' feature

**Description:**
A contained process attempted to escape the host by leveraging the Docker's 'notify on release' feature. The calling process modified relevant files that might trigger a command on the cloud host.
