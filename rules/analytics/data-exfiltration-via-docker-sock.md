# Data exfiltration via docker.sock
Sev: Low
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Local System (T1005); Exfiltration Over C2 Channel (T1041)
ReqData: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/data-exfiltration-via-docker-sock

## Description

A process inside a container issued data-export Docker Engine API requests over the docker.sock which could lead to data exfiltration.

## Attacker's goals

Exfiltrate data from inside a container via the Docker Engine API by exporting container filesystems, extracting arbitrary files, saving image layers that may contain secrets, credentials, source code, or sensitive data.

## Investigative actions

Verify whether the process and container legitimately require access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Identify what was exported (container filesystem, image layers, specific file paths) and where it was sent. Review the full command-line history of the actor process for follow-on staging or network transfer attempts. Look for other containers/hosts executing similar docker.sock data-export commands.

## Variations (fields that differ from the rule above)

### Data exfiltration via docker.sock targeting sensitive paths
Sev: Medium
Tactic: Collection (TA0009); Credential Access (TA0006); Exfiltration (TA0010)
Tech: Data from Local System (T1005); Exfiltration Over C2 Channel (T1041); Unsecured Credentials: Container API (T1552.007)

**Description:**
A process inside a container used the docker.sock Docker Engine API to extract a sensitive path (credentials, secrets, SSH or cloud configuration) from a container filesystem.

### Data exfiltration via docker.sock of another container's data

**Description:**
A process inside a container used the docker.sock Docker Engine API to export another container's filesystem, files or memory checkpoint, which could lead to data exfiltration.

### Data exfiltration via docker.sock from a first-seen container process
