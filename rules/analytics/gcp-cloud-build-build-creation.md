# GCP Cloud Build build creation
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution: Malicious Image (T1204.003)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-cloud-build-build-creation

## Description

A GCP Cloud Build build was created. Attackers can abuse Cloud Build to build attacker-controlled container images used in privilege escalation, execution, C2, exfiltration, or lateral movement.

## Attacker's goals

Build an attacker-controlled container image for use in privilege escalation, execution, command-and-control, exfiltration, or lateral movement.

## Investigative actions

Check whether the identity is expected to run Cloud Build builds in this project. Review the build steps and target images, and check if a new or rare Artifact Registry was targeted. Check whether the built image was later used to deploy a Cloud Run service or other workload.

## Variations (fields that differ from the rule above)

### First GCP Cloud Build build created in this project
Sev: Low

**Description:**
A GCP Cloud Build build was created in a project that has not had any Cloud Build activity in the last 30 days.

### GCP Cloud Build build created by an unusual identity
Sev: Low

**Description:**
A GCP Cloud Build build was created by an identity that has not created any Cloud Build builds in the last 30 days.
