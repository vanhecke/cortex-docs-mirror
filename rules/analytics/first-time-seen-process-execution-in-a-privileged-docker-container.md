# First time seen process execution in a privileged Docker container

ID: analytics/first-time-seen-process-execution-in-a-privileged-docker-container
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Containers

A process was executed in a privileged Docker container for the first time in the past 30 days.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network and gain higher privileges.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the command run from the host and understand which software initiated it. Check whether the container was started interactively (e.g., via docker exec -it) and identify who initiated the session. Review the container image and verify whether the process is expected to run inside it. Inspect the container's privilege level and assess whether running in privileged mode is justified for this workload. Look for follow-on activity from the same host or container, such as network connections, file writes, or additional process executions. Check if the same process has been seen in other containers or hosts in the organization. Determine how many hosts (agent IDs) have seen this process run in this privileged container image. A spread across many hosts suggests a fleet-wide automation pattern, while a single host is more likely a targeted or interactive reach-in.

## Variation 1: First time seen process execution in a privileged Docker container by a rare process

Name: First time seen process execution in a privileged Docker container by a rare process
Severity: Low

## Variation 2: First time seen process execution in a privileged Docker container via an interactive shell

Name: First time seen process execution in a privileged Docker container via an interactive shell
