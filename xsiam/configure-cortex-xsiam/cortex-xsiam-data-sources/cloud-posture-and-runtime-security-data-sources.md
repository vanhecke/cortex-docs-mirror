---
description: >-
  Learn more about the Cloud Posture and Runtime Security data sources in Cortex
  XSIAM.
tags:
  - cortex-xsiam
  - data-ingestion
---

# Cloud Posture and Runtime Security data sources

{% hint style="info" %}
These data sources are included with Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
{% endhint %}

Cloud Posture Management and Cloud Runtime Security have their own data sources that you can use to gain complete visibility and real-time control over security risks to your cloud data. These sources utilize cloud-native APIs to discover, contextualize, monitor, and protect assets across multi-cloud environments, as well as specialized services like Snowflake and Microsoft 365.

**Relevant Cloud Posture and Runtime data source types:**

* **Container Registry connectors**: A Runtime data source category that integrates with supported container registries like Amazon ECR, Docker Hub, and JFrog to automatically scan container images for vulnerabilities and other security risks.
* **Posture management connectors**: Provides specialized onboarding to identify misconfigurations in SaaS and data platforms like Snowflake and Microsoft 365 (Posture).
* **Discovery engine**: Performs regular scans and uses Event Assisted Ingestion (EAI) to track near-real-time changes to cloud assets and VMs.
* **Serverless function security**: Provides agentless scanning for vulnerabilities in serverless code and pipelines for AWS Lambda, GCP, and Azure functions.
* **Cloud data security (DSPM)**: Discovers and classifies sensitive data across managed storage, such as S3 and Cloud SQL, and self-managed databases.

The following Cloud Posture and Runtime Security data sources and connectors are supported:

* [AbuseIPDB](vendor-specific-data-sources-and-connectors/abuseipdb/abuseipdb)
* [Aha!](vendor-specific-data-sources-and-connectors/aha/aha)
* [AIOps](vendor-specific-data-sources-and-connectors/aiops/aiops)
* [Anomali](vendor-specific-data-sources-and-connectors/anomali/anomali)
* [Apollo.io](vendor-specific-data-sources-and-connectors/apollo.io/apollo.io)
* [AppSec Transporter applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter)
* [Articulate Global](vendor-specific-data-sources-and-connectors/articulate-global/articulate-global)
* [Asana](vendor-specific-data-sources-and-connectors/asana/asana)
* [Atlassian](vendor-specific-data-sources-and-connectors/atlassian)
* [Automox](vendor-specific-data-sources-and-connectors/automox/automox)
* [Azure Log Analytics](vendor-specific-data-sources-and-connectors/microsoft/azure-log-analytics)
* [Azure Services](vendor-specific-data-sources-and-connectors/microsoft/azure-services)
* [Box](vendor-specific-data-sources-and-connectors/box/box)
* [Businessmap](vendor-specific-data-sources-and-connectors/businessmap/businessmap)
* [Celonis](vendor-specific-data-sources-and-connectors/celonis/celonis)
* [ChatGPT Enterprise](vendor-specific-data-sources-and-connectors/chatgpt-enterprise/chatgpt-enterprise)
* [Cisco Duo](vendor-specific-data-sources-and-connectors/cisco/cisco-duo)
* [Cisco Meraki](vendor-specific-data-sources-and-connectors/cisco/cisco-meraki)
* [Claude](vendor-specific-data-sources-and-connectors/anthropic/claude)
* [ClickUp](vendor-specific-data-sources-and-connectors/clickup/clickup)
* [Contentful](vendor-specific-data-sources-and-connectors/contentful/contentful)
* [Coveo](vendor-specific-data-sources-and-connectors/coveo/coveo)
* [Cribl](vendor-specific-data-sources-and-connectors/cribl/cribl-connector)
* [Cursor](vendor-specific-data-sources-and-connectors/cursor/cursor)
* [CyberArk](vendor-specific-data-sources-and-connectors/cyberark/cyberark)
* [Databricks](vendor-specific-data-sources-and-connectors/databricks)
* [DataDog](vendor-specific-data-sources-and-connectors/datadog/datadog)
* [Docker Hub registry](vendor-specific-data-sources-and-connectors/docker/connect-docker-hub-registry)
* [Docker V2-compliant registry](vendor-specific-data-sources-and-connectors/docker/connect-docker-hub-registry)
* [DSPM Database applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-dspm-database)
* [DSPM Fileshare applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-dspm-database)
* [ElasticSearch](vendor-specific-data-sources-and-connectors/elastic/elasticsearch)
* [Forcepoint](vendor-specific-data-sources-and-connectors/forcepoint/forcepoint)
* [Gainsight](vendor-specific-data-sources-and-connectors/gainsight/gainsight)
* [Gemini Enterprise](vendor-specific-data-sources-and-connectors/gemini-enterprise/gemini-enterprise)
* [Generic MCP](vendor-specific-data-sources-and-connectors/generic/generic-mcp)
* [Generic SQL](vendor-specific-data-sources-and-connectors/generic/generic-sql)
* [GitHub](vendor-specific-data-sources-and-connectors/github/github)
* [GitLab container registry](vendor-specific-data-sources-and-connectors/gitlab/connect-gitlab-container-registry)
* [GitLab](vendor-specific-data-sources-and-connectors/gitlab/gitlab)
* [Google Workspace connector](vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-connector)
* [Google Workspace Automation and Collection](vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-automation-and-collection)
* [Harbor registry](vendor-specific-data-sources-and-connectors/harbor/connect-harbor-registry)
* [Harness](vendor-specific-data-sources-and-connectors/harness/harness)
* [IBM QRadar](vendor-specific-data-sources-and-connectors/ibm/ibm-qradar)
* [Intercom](vendor-specific-data-sources-and-connectors/intercom/intercom)
* [iZOOlogic](vendor-specific-data-sources-and-connectors/izoologic/izoologic)
* [Jamf Pro](vendor-specific-data-sources-and-connectors/jamf/jamf-pro)
* [JFrog container registry](vendor-specific-data-sources-and-connectors/jfrog/connect-jfrog-container-registry)
* [JumpCloud](vendor-specific-data-sources-and-connectors/jumpcloud/jumpcloud)
* [Koi](vendor-specific-data-sources-and-connectors/koi/koi)
* [Kubernetes](vendor-specific-data-sources-and-connectors/kubernetes)
* [Kustomer](vendor-specific-data-sources-and-connectors/kustomer/kustomer)
* [LastPass](vendor-specific-data-sources-and-connectors/lastpass/lastpass)
* [Mail Utilities](vendor-specific-data-sources-and-connectors/mail-utilities/mail-utilities)
* [Microsoft 365 (new)](vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/microsoft-365)
* [Microsoft365 (legacy)](vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/microsoft365)
* [Microsoft 365 (Posture)](vendor-specific-data-sources-and-connectors/microsoft/microsoft-365-posture/how-to-onboard-microsoft-365)
* [Microsoft 365 Copilot](vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/microsoft-365-copilot)
* [Microsoft Active Directory](vendor-specific-data-sources-and-connectors/microsoft/microsoft-active-directory)
* [Microsoft Copilot Studio](vendor-specific-data-sources-and-connectors/microsoft/microsoft-copilot-studio)
* [Microsoft Entra ID](vendor-specific-data-sources-and-connectors/microsoft/microsoft-entra-id)
* [Microsoft Graph](vendor-specific-data-sources-and-connectors/microsoft/microsoft-office-365/microsoft-graph)
* [Microsoft Identity](vendor-specific-data-sources-and-connectors/microsoft/microsoft-identity)
* [Microsoft Security Automation and Collection](vendor-specific-data-sources-and-connectors/microsoft/microsoft-security-automation-and-collection)
* [Microsoft Teams](vendor-specific-data-sources-and-connectors/microsoft/microsoft-teams)
* [M365 Automation and Collection](vendor-specific-data-sources-and-connectors/microsoft/m365-automation-and-collection)
* [Monday](vendor-specific-data-sources-and-connectors/monday/monday)
* [Monday.com](vendor-specific-data-sources-and-connectors/monday/monday.com)
* [MongoDB Atlas](vendor-specific-data-sources-and-connectors/mongodb/mongodb-atlas)
* [MongoDB Atlas (Posture)](vendor-specific-data-sources-and-connectors/mongodb/how-to-onboard-mongodb-atlas)
* [MuleSoft](vendor-specific-data-sources-and-connectors/mulesoft/mulesoft)
* [Mural](vendor-specific-data-sources-and-connectors/mural/mural)
* [Nintex Workflow Cloud](vendor-specific-data-sources-and-connectors/nintex-workflow-cloud/nintex-workflow-cloud)
* [Okta](vendor-specific-data-sources-and-connectors/okta)
* [Oracle](vendor-specific-data-sources-and-connectors/oracle/oracle)
* [PagerDuty](vendor-specific-data-sources-and-connectors/pagerduty)
* [Ping Identity](vendor-specific-data-sources-and-connectors/ping-identity/pingone/ping-identity)
* [Pipedrive](vendor-specific-data-sources-and-connectors/pipedrive)
* [Qualtrics](vendor-specific-data-sources-and-connectors/qualtrics/qualtrics)
* [Redis Labs](vendor-specific-data-sources-and-connectors/redis-labs/redis-labs)
* [Registry Scanner applet](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-registry-scanner)
* [Salesforce](vendor-specific-data-sources-and-connectors/salesforce)
* [SAP Ariba](vendor-specific-data-sources-and-connectors/sap/sap-ariba)
* [Sentry](vendor-specific-data-sources-and-connectors/sentry/sentry)
* [ServiceNow automation and collection](vendor-specific-data-sources-and-connectors/servicenow/servicenow-automation-and-collection)
* [ServiceNow](vendor-specific-data-sources-and-connectors/servicenow/servicenow)
* [Shopify](vendor-specific-data-sources-and-connectors/shopify/shopify)
* [Slack](vendor-specific-data-sources-and-connectors/slack)
* [SMB](vendor-specific-data-sources-and-connectors/smb/smb)
* [Snowflake](vendor-specific-data-sources-and-connectors/snowflake/how-to-onboard-snowflake)
* [Sonatype Nexus registry](vendor-specific-data-sources-and-connectors/sonatype-nexus/connect-sonatype-nexus-registry)
* [Splunk](vendor-specific-data-sources-and-connectors/splunk)
* [Sumo Logic](vendor-specific-data-sources-and-connectors/sumo-logic/sumo-logic)
* [Terraform](vendor-specific-data-sources-and-connectors/terraform/terraform)
* [VMware](vendor-specific-data-sources-and-connectors/vmware/vmware)
* [Workday Automation and Collection](vendor-specific-data-sources-and-connectors/workday/workday-automation-and-collection)
* [Workday](vendor-specific-data-sources-and-connectors/workday/workday)
* [YouTrack](vendor-specific-data-sources-and-connectors/youtrack/youtrack)
* [Zendesk](vendor-specific-data-sources-and-connectors/zendesk/zendesk)
* [Zscaler](vendor-specific-data-sources-and-connectors/zscaler/zscaler)
* [AppSec Transporter](generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter)
