# Suspicious docker image download from an unusual repository
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution: Malicious Image (T1204.003)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-docker-image-download-from-an-unusual-repository

## Description

The agent has pulled a docker image from a repository for the first time.

## Attacker's goals

Adversaries may rely on a user running a malicious image to facilitate execution.

## Investigative actions

Scan the docker image that was pulled. Check the repository designation. Check on which other agents the docker image is being used.

## Variations (fields that differ from the rule above)

### Suspicious docker image download from an unrecognized registry
Sev: Low

**Description:**
The agent has pulled a docker image from a registry that has never been used in the organization.

### Suspicious docker image download from an unrecognized repository
Sev: Low

**Description:**
The agent has pulled a docker image from a repository that has never been used in the organization.
