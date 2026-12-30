# Remote code execution via docker.sock

ID: analytics/remote-code-execution-via-docker-sock
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609), Command and Scripting Interpreter: Container CLI/API (T1059.013), Escape to Host (T1611)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics

A process inside a container issued a Docker Engine API request over the docker.sock Unix socket that can lead to remote code execution on another container or the host.

## Goal

Execute arbitrary code on another container or the host from inside a container by abusing the Docker Engine API over docker.sock.

## Response

Verify whether the process and container legitimately require write access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Review the full command-line history of the actor process for suspicious activity.

## Variation 1: Remote code execution via docker.sock with a suspicious payload

Name: Remote code execution via docker.sock with a suspicious payload
Severity: Medium
Description: A process inside a container issued a Docker Engine API code-execution request over the docker.sock Unix socket, and the executed command contained suspicious payload.

## Variation 2: Remote code execution via docker.sock from a first-seen container process

Name: Remote code execution via docker.sock from a first-seen container process
Severity: Low
Description: A process inside a container issued a Docker Engine API code-execution request over the docker.sock Unix socket. This container-image and process pair has not been seen issuing socket commands before in this organization, and the command line itself is not an established one on this host population.
