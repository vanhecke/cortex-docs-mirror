# Docker resource deletion via docker.sock
Sev: Informational
Tactic: Impact (TA0040); Stealth (TA0005); Defense Impairment (TA0112)
Tech: Service Stop (T1489); Indicator Removal (T1070); Data Destruction (T1485); Disable or Modify Tools (T1685)
ReqData: XDR Agent
Tags: Containers, Container Runtime Socket Abuse Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/docker-resource-deletion-via-docker-sock

## Description

A process inside a container sent an HTTP DELETE request to the Docker Engine API over a container runtime socket to delete a container, image, network or volume. The command line is rare in the organization.

## Attacker's goals

Delete Docker resources (containers, images, networks, volumes) from inside a container to disrupt services, destroy evidence, or remove a security agent.

## Investigative actions

Verify whether the process and container legitimately require write access to docker.sock. Inspect the container's mounts to confirm docker.sock is exposed. Identify the deleted resource and whether it was a security, monitoring or production workload container. Review the full command-line history of the actor process for follow-on container escape or evidence-destruction attempts. Look for other containers/hosts executing similar docker.sock delete operations.

## Variations (fields that differ from the rule above)

### Docker resource deletion via docker.sock targeting a security agent container
Sev: Medium

**Description:**
A process inside a container sent an HTTP DELETE request to the Docker Engine API over a container runtime socket to delete a container whose name matches a security or monitoring agent.

### Docker resource deletion via docker.sock using a first-seen command line
Sev: Low
