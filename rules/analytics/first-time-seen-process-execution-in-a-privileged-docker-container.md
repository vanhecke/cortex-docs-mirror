# First time seen process execution in a privileged Docker container
Sev: Informational
Tactic: Execution (TA0002)
Tech: Container Administration Command (T1609)
ReqData: XDR Agent
Tags: Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-time-seen-process-execution-in-a-privileged-docker-container

## Description

A process was executed in a privileged Docker container for the first time in the past 30 days.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network and gain higher privileges.

## Investigative actions

Investigate the processes being spawned on the host for malicious activities. Correlate the command run from the host and understand which software initiated it. Check whether the container was started interactively (e.g., via docker exec -it) and identify who initiated the session. Review the container image and verify whether the process is expected to run inside it. Inspect the container's privilege level and assess whether running in privileged mode is justified for this workload. Look for follow-on activity from the same host or container, such as network connections, file writes, or additional process executions. Check if the same process has been seen in other containers or hosts in the organization. Determine how many hosts (agent IDs) have seen this process run in this privileged container image. A spread across many hosts suggests a fleet-wide automation pattern, while a single host is more likely a targeted or interactive reach-in.

## Variations (fields that differ from the rule above)

### First time seen process execution in a privileged Docker container by a rare process
Sev: Low

### First time seen process execution in a privileged Docker container via an interactive shell
