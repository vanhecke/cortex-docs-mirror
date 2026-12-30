# Manual Onboarding

Path: Cortex Cloud APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/manual-onboarding
Part: 2 of 10
## Create a manually provisioned cloud integration instance

> Create a cloud integration instance from manually provisioned CSP resources (the `MANUAL` provisioning method). To connect a pending cloud instance after you deploy a Cortex-generated template, use `POST /public_api/v1/cloud_onboarding/create_custom_connector` instead. Use this endpoint after you have:\
> \
> 1. Called `POST /public_api/v1/cloud_onboarding/get_manual_connector_identifiers` to obtain the identifiers file.\
> 2. Created all required CSP resources (IAM roles, service accounts, audit-log infrastructure) using the values in the `identifiers` section.\
> 3. Populated the `manual_details` section of the identifiers file with the values retrieved from your CSP environment.\
> \
> Provide the same `cloud_provider`, `scope`, `scan_mode`, and capability configuration used when generating the identifiers, together with the completed `manual_details` object.\
> \
> **CSP support:** AWS, Azure, and GCP only.\
> \
> **Scan modes:** `MANAGED` (recommended) or `OUTPOST`. When `scan_mode` is `OUTPOST`, `outpost_id` is required — retrieve the outpost ID from `POST /public_api/v1/cloud_onboarding/get_outposts`.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

