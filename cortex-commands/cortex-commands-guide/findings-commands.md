---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Findings commands

* [getFindings](#getfindings)

### getFindings

***

Returns a list of findings based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Required |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| asset\_ids        | A comma-separated list of asset IDs to filter findings by.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| asset\_names      | A comma-separated list of asset names to filter findings by.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Optional |
| asset\_categories | A comma-separated list of asset categories to filter findings by. Possible values are: Account, Agent, AI Pipeline Job, AI Workspace, API Endpoint, API Gateway, API Specification, Application, Audit Logs, Backup, Certificate, Certificate Management, CICD Instance, CICD Pipeline, Cloud Service Account, Configuration Management, Container Image, Container Image Repository, Container Instance, Container Registry, Database, Dataset, Device, Disk, Domain, Event Management, External Identity Provider, General Device, Human Identity, IaC Resource, IAM Access Keys, IAM Group, IAM Policy, Image Registry, Internet Gateway, Key Management, Kubernetes Cluster, Kubernetes Resource, Load Balancer, Logging And Monitoring, Model, Model Endpoint, Network Interface, Network Security, Notebook, Organization, Organizational Policy, Organizational Unit, Other, Policy Statement, Repository, Secret, Secret Management, Security Center, Security Group, Serverless Function, Service, Software Package, Storage Bucket, Subnet, Threat Detection, VCS Organization, Virtual Network, VM Image, VM Instance, Vulnerability Management, Web. | Optional |
| asset\_classes    | A comma-separated list of asset classes to filter findings by. Possible values are: AI, API, Application, Code, Compute, Data, Device, External Surface, Identity, Management, Network, Organization, Other, Security Services.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Optional |
| categories        | A comma-separated list of finding categories to filter findings by. Possible values are: Configuration, Vulnerability, Malware, Identity, Data, Code, Posture, Brand protection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| finding\_sources  | A comma-separated list of finding sources to filter findings by. Possible values are: Cortex agentless scanner, Cortex agent, Tenable, Qualys, Checkmarx, Veracode, Semgrep, Snyk, Github advanced security, Sonarqube, Zap, Nuclei, Mend, Blackduck, External code scanner, Cortex appsec, Cortex attack surface management, Cortex attack surface testing, Cortex network scanner, Cortex container registry scanner, Cortex serverless function scanner, Cortex cli scanner, Cortex data security, Rapid7 insightvm, Third party scanner.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Optional |
| filter\_object    | A JSON string representing a raw filter object. If provided, this overrides all other filter arguments.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Optional |
| limit             | The maximum number of findings to return. Default is 50.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| page\_size        | The number of findings to return per page. When set, manual pagination is used and limit is ignored.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Optional |
| page              | The page number to return, starting from zero. When set, manual pagination is used and limit is ignored.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Finding.id** _unknown_

The unique identifier of the finding.

**Core.Finding.name** _string_

The name of the finding.

**Core.Finding.category** _string_

The category of the finding (e.g., VULNERABILITY).

**Core.Finding.description** _string_

The detailed description of the finding.

**Core.Finding.first\_observed** _string_

The timestamp when the finding was first observed (in milliseconds).

**Core.Finding.last\_observed** _string_

The timestamp when the finding was last observed (in milliseconds).

**Core.Finding.asset\_id** _unknown_

The unique identifier of the asset associated with the finding.

**Core.Finding.asset\_name** _string_

The name of the asset associated with the finding.

**Core.Finding.asset\_class** _string_

The class of the asset (e.g., Compute).

**Core.Finding.asset\_category** _string_

The category of the asset (e.g., Container Instance).

**Core.Finding.asset\_type** _string_

The type of the asset (e.g., Container Instance).

**Core.Finding.asset\_group\_ids** _unknown_

The list of asset group IDs associated with the finding.

**Core.Finding.normalized\_fields** _unknown_

Normalized fields containing structured finding data (e.g., vulnerability details, software package info).

**Core.Finding.extended\_fields** _unknown_

Extended fields containing additional finding metadata and source-specific information.

**Core.FindingMetadata.filtered\_count** _number_

The total number of findings that match the filter criteria.

**Core.FindingMetadata.returned\_count** _number_

The actual number of findings returned in this response.

</details>
