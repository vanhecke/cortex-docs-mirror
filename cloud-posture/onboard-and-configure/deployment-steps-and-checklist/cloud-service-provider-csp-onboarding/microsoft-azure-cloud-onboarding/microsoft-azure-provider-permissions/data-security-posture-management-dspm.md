---
description: >-
  Review the Microsoft Azure Data Security Posture Management (DSPM) permissions
  that Cortex Cloud requests during cloud onboarding, organized by role and
  policy.
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Data Security Posture Management (DSPM) permissions

Conditional (opt-in). Deployed only when Data Security Posture Management is enabled. This capability assesses how customer data is stored, configured, and protected by reading data-store metadata, sampling data content for classification, and inspecting encryption and network configuration.

The following table lists the roles and policies that Cortex Cloud uses for Data Security Posture Management (DSPM):

| Role or policy                                                                                                                                                           | Description                                                                                                                                                                      | Created when                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| [DSPM Resource Group Connector Role (dspmConnectorRGRole-{suffix})](data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix) | Custom Azure RBAC role granting permission to manage scanning infrastructure inside the Cortex Cloud-created resource group.                                                     | DSPM capability enabled.    |
| [DSPM Connector Role (dspmConnectorRole-{suffix})](data-security-posture-management-dspm/dspm-connector-role-dspmconnectorrole-suffix)                                   | Custom Azure RBAC role granting permission to approve storage account private endpoint connections and read storage blob and file share data.                                    | DSPM capability enabled.    |
| [DSPM Read Role (dspmRole-{suffix})](data-security-posture-management-dspm/dspm-read-role-dspmrole-suffix)                                                               | Custom Azure RBAC role granting read access to customer data-store metadata and the ability to sample data content from supported data services for security posture assessment. | DSPM capability enabled.    |
| [Key Vault Crypto Service Encryption User (Built-in)](data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in)                           | Microsoft built-in Azure RBAC role granting permission to wrap and unwrap encryption keys via Azure Key Vault.                                                                   | DSPM capability is enabled. |
