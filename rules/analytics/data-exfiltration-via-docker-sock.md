# Data exfiltration via docker.sock

ID: analytics/data-exfiltration-via-docker-sock
Severity: Low
Type: analytics
MITRE: Data from Local System (T1005), Exfiltration Over C2 Channel (T1041)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics

A process inside a container issued data-export Docker Engine API requests over the docker.sock which could lead to data exfiltration.

## Goal

Exfiltrate data from inside a container via the Docker Engine API by exporting container filesystems, extracting arbitrary files, saving image layers that may contain secrets, credentials, source code, or sensitive data.

## Response

Verify whether the process and container legitimately require access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Identify what was exported (container filesystem, image layers, specific file paths) and where it was sent. Review the full command-line history of the actor process for follow-on staging or network transfer attempts. Look for other containers/hosts executing similar docker.sock data-export commands.

## Variation 1: Data exfiltration via docker.sock targeting sensitive paths

Name: Data exfiltration via docker.sock targeting sensitive paths
Severity: Medium
Description: A process inside a container used the docker.sock Docker Engine API to extract a sensitive path (credentials, secrets, SSH or cloud configuration) from a container filesystem.
MITRE: Data from Local System (T1005), Exfiltration Over C2 Channel (T1041), Unsecured Credentials: Container API (T1552.007)
Tactics: Collection (TA0009), Credential Access (TA0006), Exfiltration (TA0010)

## Variation 2: Data exfiltration via docker.sock of another container's data

Name: Data exfiltration via docker.sock of another container's data
Description: A process inside a container used the docker.sock Docker Engine API to export another container's filesystem, files or memory checkpoint, which could lead to data exfiltration.

## Variation 3: Data exfiltration via docker.sock from a first-seen container process

Name: Data exfiltration via docker.sock from a first-seen container process
