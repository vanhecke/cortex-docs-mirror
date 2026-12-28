---
description: >-
  Review the Google Cloud Platform (GCP) Serverless Scan permissions that Cortex
  Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Serverless Scan permissions

These permissions allow Cortex Cloud to perform vulnerability and code scanning of GCP serverless workloads by reading Cloud Function metadata, downloading function source code, and retrieving the corresponding deployment objects from Cloud Storage. They are bundled into a custom role, `OutpostServerlessScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex Cloud uses for Serverless Scan:

| Role or policy                                                                                                                                            | Description                                                                                                                                                                                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [OutpostServerlessScannerConnectorRole](serverless-scan/outpostserverlessscannerconnectorrole)                                                            | Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope.                                                                                                                                                                               |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | Allows the Cortex Cloud serverless scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can perform Cloud Functions source-code reads via the `OutpostServerlessScannerConnectorRole` without requiring a long-lived service-account key. |
