---
description: Every column the CSV import accepts, in the required order.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: CSV column contract

This appendix lists every column the import parser accepts, in the required order.

The header row must match the contract exactly — the same column names, in the same order, with no additional or missing columns. A mismatch fails the entire file with INVALID\_CSV\_HEADERS.

The five key columns — name, provider, section, filterType, and criteriaValues — identify the application. Import never changes them. The Changeable by import column marks the 15 columns an import can change on an existing application.

The Empty cell on update column states what an empty cell does to an existing application when the row updates that application. On a row that creates an application, an empty optional cell leaves the field unset or applies the same default.

| #  | Column                 | Required | Type         | Carries               | Notes                                                                                                                                                                                         | Changeable by import | Empty cell on update |
| -- | ---------------------- | -------- | ------------ | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------- |
| 1  | name                   | ✓        | Single value | Key                   | The application name. Must be non-empty.                                                                                                                                                      | ✗                    | —                    |
| 2  | description            | ✗        | Single value | Descriptive           | Free text.                                                                                                                                                                                    | ✓                    | Cleared              |
| 3  | provider               | ✓        | Single value | Key (asset selection) | Must be valid for the chosen section. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values).             | ✗                    | —                    |
| 4  | section                | ✓        | Single value | Key (asset selection) | code or run.                                                                                                                                                                                  | ✗                    | —                    |
| 5  | filterType             | ✓        | Single value | Key (asset selection) | Must be valid for the chosen section. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values).             | ✗                    | —                    |
| 6  | criteriaValues         | ✓        | Multi-value  | Key (asset selection) | At least one value. Format depends on filterType. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values). | ✗                    | —                    |
| 7  | businessCriticality    | ✗        | Single value | Risk posture          | Critical, High, Medium, Low. Consumed by Urgency as Application Criticality.                                                                                                                  | ✓                    | Reset to Medium      |
| 8  | status                 | ✗        | Single value | Operational state     | ACTIVE, SUNSET, DEMO, DORMANT, IN\_DEVELOPMENT.                                                                                                                                               | ✓                    | Reset to ACTIVE      |
| 9  | type                   | ✗        | Multi-value  | Operational state     | SAAS, MOBILE, AI, DESKTOP, OTHER.                                                                                                                                                             | ✓                    | Reset to SAAS        |
| 10 | businessUnit           | ✗        | Single value | Ownership             | Free text.                                                                                                                                                                                    | ✓                    | Cleared              |
| 11 | businessOwners         | ✗        | Multi-value  | Ownership             | Free text entries. Email addresses and group names are both accepted.                                                                                                                         | ✓                    | Cleared              |
| 12 | vpEngOwners            | ✗        | Multi-value  | Ownership             | Free text entries.                                                                                                                                                                            | ✓                    | Cleared              |
| 13 | securityChampionOwners | ✗        | Multi-value  | Ownership             | Free text entries.                                                                                                                                                                            | ✓                    | Cleared              |
| 14 | devopsItOwners         | ✗        | Multi-value  | Ownership             | Free text entries.                                                                                                                                                                            | ✓                    | Cleared              |
| 15 | notificationLink       | ✗        | Single value | Routing               | Free text. One value per application.                                                                                                                                                         | ✓                    | Cleared              |
| 16 | ticketingLink          | ✗        | Single value | Routing               | Free text. One value per application.                                                                                                                                                         | ✓                    | Cleared              |
| 17 | deploymentType         | ✗        | Multi-value  | Operational state     | IAAS, K8S, PAAS, HYBRID, ON\_PREMISES, N/A.                                                                                                                                                   | ✓                    | Reset to N/A         |
| 18 | dataClassification     | ✗        | Single value | Risk posture          | CONFIDENTIAL, PUBLIC, HIGHLY\_SENSITIVE, UNKNOWN.                                                                                                                                             | ✓                    | Reset to UNKNOWN     |
| 19 | applicationExposure    | ✗        | Single value | Risk posture          | EXTERNAL, INTERNAL, UNKNOWN.                                                                                                                                                                  | ✓                    | Reset to UNKNOWN     |
| 20 | tags                   | ✗        | Multi-value  | Custom attributes     | key:value pairs. Maximum seven tags per application.                                                                                                                                          | ✓                    | Cleared              |

Four separate ownership fields are provided so that the accountable party at each tier is recorded against the application and can be filtered on.

Multi-value cells. Separate multiple values in one cell with the pipe character `|`. Values are trimmed, and empty segments are discarded.

<br>
