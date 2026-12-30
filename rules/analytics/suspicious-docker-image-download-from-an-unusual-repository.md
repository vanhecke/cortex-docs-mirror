# Suspicious docker image download from an unusual repository

ID: analytics/suspicious-docker-image-download-from-an-unusual-repository
Severity: Informational
Type: analytics_bioc
MITRE: User Execution: Malicious Image (T1204.003)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

The agent has pulled a docker image from a repository for the first time.

## Goal

Adversaries may rely on a user running a malicious image to facilitate execution.

## Response

Scan the docker image that was pulled. Check the repository designation. Check on which other agents the docker image is being used.

## Variation 1: Suspicious docker image download from an unrecognized registry

Name: Suspicious docker image download from an unrecognized registry
Severity: Low
Description: The agent has pulled a docker image from a registry that has never been used in the organization.

## Variation 2: Suspicious docker image download from an unrecognized repository

Name: Suspicious docker image download from an unrecognized repository
Severity: Low
Description: The agent has pulled a docker image from a repository that has never been used in the organization.
