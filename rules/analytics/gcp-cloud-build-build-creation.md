# GCP Cloud Build build creation

ID: analytics/gcp-cloud-build-build-creation
Severity: Informational
Type: analytics_bioc
MITRE: User Execution: Malicious Image (T1204.003)
Tactics: Execution (TA0002)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP Cloud Build build was created. Attackers can abuse Cloud Build to build attacker-controlled container images used in privilege escalation, execution, C2, exfiltration, or lateral movement.

## Goal

Build an attacker-controlled container image for use in privilege escalation, execution, command-and-control, exfiltration, or lateral movement.

## Response

Check whether the identity is expected to run Cloud Build builds in this project. Review the build steps and target images, and check if a new or rare Artifact Registry was targeted. Check whether the built image was later used to deploy a Cloud Run service or other workload.

## Variation 1: First GCP Cloud Build build created in this project

Name: First GCP Cloud Build build created in this project
Severity: Low
Description: A GCP Cloud Build build was created in a project that has not had any Cloud Build activity in the last 30 days.

## Variation 2: GCP Cloud Build build created by an unusual identity

Name: GCP Cloud Build build created by an unusual identity
Severity: Low
Description: A GCP Cloud Build build was created by an identity that has not created any Cloud Build builds in the last 30 days.
