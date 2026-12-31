# Managed Services Overview
Applies to: XSIAM XDR CLOUD
src: xsiam-api/managed-services/managed-services-overview, xdr-api/managed-services/managed-services-overview, cortex-cloud-api/managed-services/managed-services-overview

Public endpoints are provided for MTH (Managed Threat Hunting) and MDR (Managed Detection and Response) child tenants to manage reports, comments, and assignment-related operations.

## Authentication

All endpoints require API key based authentication using the x-xdr-auth-id and Authorization headers.

## Supported Tenants

Access is limited to MTH Child and MDR Child tenants only.

## Timestamps

All timestamps must be in milliseconds since the Unix epoch (UTC).

**Note:**
**Required licenses:** MDR, MTH, Managed Cortex Pro, Managed Cortex Premium
