---
description: >-
  Learn more about the Cloud Posture and Runtime Security data sources in Cortex
  Cloud.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Cloud Posture and Runtime Security data sources

Cortex Cloud Posture Management and Cortex Cloud Runtime Security have their own data sources that you can use to gain complete visibility and real-time control over security risks to your cloud data. These sources utilize cloud-native APIs to discover, contextualize, monitor, and protect assets across multi-cloud environments, as well as specialized services like Snowflake and Microsoft 365.

**Relevant Cloud Posture and Runtime data source types:**

* **Container Registry connectors**: A Runtime data source category that integrates with supported container registries like Amazon ECR, Docker Hub, and JFrog to automatically scan container images for vulnerabilities and other security risks.
* **Posture management connectors**: Provides specialized onboarding to identify misconfigurations in SaaS and data platforms like Snowflake and Microsoft 365 (Posture).
* **Discovery engine**: Performs regular scans and uses Event Assisted Ingestion (EAI) to track near-real-time changes to cloud assets and VMs.
* **Serverless function security**: Provides agentless scanning for vulnerabilities in serverless code and pipelines for AWS Lambda, GCP, and Azure functions.
* **Cloud data security (DSPM)**: Discovers and classifies sensitive data across managed storage, such as S3 and Cloud SQL, and self-managed databases.

The following Cloud Posture and Runtime Security data sources and connectors are supported:

* [AbuseIPDB](vendor-specific-data-sources/abuseipdb/abuseipdb)
* [AIOps](vendor-specific-data-sources/aiops/aiops)
* [Anomali](vendor-specific-data-sources/anomali/anomali)
* [AppSec Transporter applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter)
* [Atlassian](vendor-specific-data-sources/atlassian)
* [Claude](vendor-specific-data-sources/anthropic/claude)
* [Cribl](vendor-specific-data-sources/cribl/cribl-connector)
* [CyberArk](vendor-specific-data-sources/cyberark/cyberark)
* [Databricks](vendor-specific-data-sources/databricks)
* [Docker Hub registry](vendor-specific-data-sources/docker/connect-docker-hub-registry)
* [Docker V2-compliant registry](vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry)
* [DSPM Database applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-dspm-database)
* [DSPM Fileshare applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-dspm-fileshare)
* [ElasticSearch](vendor-specific-data-sources/elastic/elasticsearch)
* [Generic MCP](vendor-specific-data-sources/generic/generic-mcp)
* [Generic SQL](vendor-specific-data-sources/generic/generic-sql)
* [GitHub](vendor-specific-data-sources/github/github)
* [GitLab container registry](vendor-specific-data-sources/gitlab/connect-gitlab-container-registry)
* [Google Workspace connector](vendor-specific-data-sources/google/google-workspace/google-workspace-connector)
* [Google Workspace Automation and Collection](vendor-specific-data-sources/google/google-workspace/google-workspace-automation-and-collection)
* [Harbor registry](vendor-specific-data-sources/harbor/connect-harbor-registry)
* [IBM QRadar](vendor-specific-data-sources/ibm/ibm-qradar)
* [iZOOlogic](vendor-specific-data-sources/izoologic/izoologic)
* [JFrog container registry](vendor-specific-data-sources/jfrog/connect-jfrog-container-registry)
* [Koi](vendor-specific-data-sources/koi/koi)
* [Kubernetes](vendor-specific-data-sources/kubernetes)
* [Mail Utilities](vendor-specific-data-sources/mail-utilities/mail-utilities)
* [Microsoft 365 (new)](vendor-specific-data-sources/microsoft/microsoft-365-new)
* [Microsoft365 (legacy)](vendor-specific-data-sources/microsoft/microsoft365-legacy)
* [Microsoft 365 (Posture)](vendor-specific-data-sources/microsoft/microsoft-365-posture)
* [Microsoft Active Directory](vendor-specific-data-sources/microsoft/microsoft-active-directory)
* [Microsoft Entra ID](vendor-specific-data-sources/microsoft/microsoft-entra-id)
* [Microsoft Graph](vendor-specific-data-sources/microsoft/microsoft-graph)
* [Microsoft Identity](vendor-specific-data-sources/microsoft/microsoft-identity)
* [Microsoft Security Automation and Collection](vendor-specific-data-sources/microsoft/microsoft-security-automation-and-collection)
* [Microsoft Teams](vendor-specific-data-sources/microsoft/microsoft-teams)
* [M365 Automation and Collection](vendor-specific-data-sources/microsoft/m365-automation-and-collection)
* [Monday](vendor-specific-data-sources/monday/monday)
* [MongoDB Atlas](vendor-specific-data-sources/mongodb/mongodb-atlas)
* [Okta](vendor-specific-data-sources/okta)
* [PagerDuty Automation and Collection](vendor-specific-data-sources/pagerduty/pagerduty-automation-and-collection)
* [Registry Scanner applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-registry-scanner)
* [Salesforce](vendor-specific-data-sources/salesforce)
* [ServiceNow automation and collection](vendor-specific-data-sources/servicenow/servicenow-automation-and-collection)
* [ServiceNow](vendor-specific-data-sources/servicenow/servicenow)
* [Slack](vendor-specific-data-sources/slack)
* [SMB](vendor-specific-data-sources/smb/smb)
* [Snowflake](vendor-specific-data-sources/snowflake/how-to-onboard-snowflake)
* [Sonatype Nexus registry](vendor-specific-data-sources/sonatype-nexus-registry/connect-sonatype-nexus-registry)
* [Zendesk](vendor-specific-data-sources/zendesk/zendesk)
* [Zscaler](vendor-specific-data-sources/zscaler/zscaler)
