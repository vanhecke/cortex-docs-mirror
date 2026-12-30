# Information gathering via docker.sock

ID: analytics/information-gathering-via-docker-sock
Severity: Informational
Type: analytics
MITRE: Container and Resource Discovery (T1613), System Information Discovery (T1082)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics

A process inside a container queried the Docker Engine API over the docker.sock Unix socket to enumerate Docker resources (containers, images, networks, secrets, etc.).

## Goal

Discover Docker resources (containers, images, networks, secrets) from inside a container to escape to the host, move laterally, or steal secrets.

## Response

Verify whether the process and container legitimately require access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Review the full command-line history of the actor process for follow-on container escape or secret-extraction attempts. Look for other containers/hosts executing similar docker.sock probes.

## Variation 1: Information gathering via docker.sock via a programmatic socket connection

Name: Information gathering via docker.sock via a programmatic socket connection
Severity: Low
Description: A process inside a container opened the Docker Engine API socket directly from code (an AF_UNIX socket connection, with no command-line socket flag) and used it to enumerate Docker resources. Routine tooling reaches the socket through a documented client flag. Opening it programmatically both hides the socket path from command-line inspection and indicates the caller was purpose-built for this API.

## Variation 2: Information gathering via docker.sock using multiple distinct API calls

Name: Information gathering via docker.sock using multiple distinct API calls
Severity: Low
Description: A process inside a container issued several distinct Docker Engine API reconnaissance calls over the docker.sock Unix socket within a short period. Distinct calls are counted after normalization, so repeating one call with a changing container ID does not qualify. Several genuinely different calls in one window is the shape of an enumeration sweep rather than a routine health check.
