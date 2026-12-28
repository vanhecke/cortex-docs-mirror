---
description: Activate, provision, grant access, and configure Cortex AgentiX.
tags:
  - cortex-agentix
---

# Onboarding checklist

Onboarding Cortex AgentiX involves establishing core environments first, such as activating a tenant, assigning user roles, and configuring agents.

![](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-d3b2d9278b1c149bd99f242c5872347d8a3ced29%2Ffae81c268dece1bc85c37ba83d9dc6b3aae1d931b08a312e2963ea631f6f0c6f.png?alt=media)

| Step                            | Details                                                                                                                                                                                                                                                                                                                                                                    | See More                                                                                       |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1. Activation and initial setup | <ul><li>Activate Cortex AgentiX in Cortex Gateway</li><li>Enable access to Palo Alto Networks resources</li></ul>                                                                                                                                                                                                                                                          | [Activate Cortex AgentiX](activate-cortex-agentix)                                             |
| 2. Set up users and roles       | Assign initial administrator and analyst user roles, create user groups, and assign roles to those groups (recommended) to a limited number of users initially. You can update this later.                                                                                                                                                                                 | [Roles management](../../configure-cortex-agentix/users-and-roles-management/roles-management) |
| 3: Configure content            | <p>Use the Data Sources Onboarding wizard to configure the priority content for your use cases that you want to ingest into Cortex AgentiX.</p><p>Configure/enable a key Threat Intelligence feed, such as the Unit 42 Intelligence feed, to enrich incoming issues. This ensures that as soon as a log/alert hits the Data Lake, it has the latest malicious context.</p> | [Install and configure content](install-and-configure-content)                                 |

Your Cortex AgentiX tenant is now operational and is ingesting data.
