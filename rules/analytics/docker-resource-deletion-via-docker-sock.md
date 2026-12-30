# Docker resource deletion via docker.sock

ID: analytics/docker-resource-deletion-via-docker-sock
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489), Indicator Removal (T1070), Data Destruction (T1485), Disable or Modify Tools (T1685)
Tactics: Impact (TA0040), Stealth (TA0005), Defense Impairment (TA0112)
Data sources: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics

A process inside a container sent an HTTP DELETE request to the Docker Engine API over a container runtime socket to delete a container, image, network or volume. The command line is rare in the organization.

## Goal

Delete Docker resources (containers, images, networks, volumes) from inside a container to disrupt services, destroy evidence, or remove a security agent.

## Response

Verify whether the process and container legitimately require write access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Identify the deleted resource and whether it was a security, monitoring or production workload container. Review the full command-line history of the actor process for follow-on container escape or evidence-destruction attempts. Look for other containers/hosts executing similar docker.sock delete operations.

## Variation 1: Docker resource deletion via docker.sock targeting a security agent container

Name: Docker resource deletion via docker.sock targeting a security agent container
Severity: Medium
Description: A process inside a container sent an HTTP DELETE request to the Docker Engine API over a container runtime socket to delete a container whose name matches a security or monitoring agent.

## Variation 2: Docker resource deletion via docker.sock using a first-seen command line

Name: Docker resource deletion via docker.sock using a first-seen command line
Severity: Low
