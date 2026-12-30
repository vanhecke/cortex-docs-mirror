# Managed Services Overview

Path: Cortex XSIAM APIs > Managed Services > Managed Services Overview
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/managed-services-overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/managed-services/managed-services-overview
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/managed-services-overview
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam

Public endpoints are provided for MTH (Managed Threat Hunting) and MDR (Managed Detection and Response) child tenants to manage reports, comments, and assignment-related operations.

## Authentication

All endpoints require API key based authentication using the x-xdr-auth-id and Authorization headers.

## Supported Tenants

Access is limited to MTH Child and MDR Child tenants only.

## Timestamps

All timestamps must be in milliseconds since the Unix epoch (UTC).

> **Note:** **Required licenses:** MDR, MTH, Managed XSIAM Pro, Managed XSIAM Premium
