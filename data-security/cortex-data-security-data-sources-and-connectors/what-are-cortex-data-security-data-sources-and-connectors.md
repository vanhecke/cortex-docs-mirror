---
description: >-
  Learn more about Cortex Data Security data sources and connectors with a
  unified approach to integrations.
tags:
  - cortex-data-security
---

# What are Cortex Data Security data sources and connectors?

Data sources and connectors are the foundational mechanisms used to ingest security and operational data, including logs, events, and asset metadata, into Cortex Data Security for analysis, correlation, and response. By consolidating data from diverse origins like cloud environments, SaaS platforms, and on-premises infrastructure, Cortex Data Security constructs a comprehensive and contextualized "security story" used to identify misconfigurations and prioritize risk.

### Explore this chapter

<table data-view="cards"><thead><tr><th>Topic</th><th data-card-target data-type="content-ref">Learn more</th></tr></thead><tbody><tr><td>Complete data source and connector catalog</td><td><a href="what-is-the-data-source-and-connector-catalog">what-is-the-data-source-and-connector-catalog</a></td></tr><tr><td>Vendor-specific data sources and connectors</td><td><a href="vendor-specific-data-sources-and-connectors">vendor-specific-data-sources-and-connectors</a></td></tr><tr><td>Connectors</td><td><a href="connectors">connectors</a></td></tr><tr><td>Standard data sources</td><td><a href="standard-data-sources">standard-data-sources</a></td></tr><tr><td>Cloud service provider (CSP) onboarding</td><td><a href="cloud-service-provider-csp-onboarding">cloud-service-provider-csp-onboarding</a></td></tr><tr><td>Generic on-premise data collectors</td><td><a href="generic-on-premise-data-collectors">generic-on-premise-data-collectors</a></td></tr><tr><td>Administration and troubleshooting</td><td><a href="administration-and-troubleshooting">administration-and-troubleshooting</a></td></tr></tbody></table>

### Clarifying terminology: Data sources and Connectors

In the Cortex Data Security user interface (UI), configuring ingestion involves different areas and terminologies depending on the type of connection and your tenant onboarding date. While Cortex Data Security is introducing connectors as a new, unified approach to ingestion, traditional Data Source methods remain supported .

In the current intermediate state, it is important to understand how these terms relate to each other:

* **Data sources**: Represents the traditional method for any integration that provides data to Cortex Data Security. In this documentation, Data Source is used as the category for these traditional ingestion methods, which include:
  * **Data collectors**: Built-in tools primarily focused on raw log ingestion. This includes core ingestion functionalities found using the Data Source Onboarder .
  * **Broker VM applets**: Specialized applications running on the Broker VM that function as collectors, such as the DSPM Fileshare.
* **Connectors**: The new, unified mechanism for data ingestion. For supported vendors, a Connector groups multiple security capabilities, such as Identity Posture and Data Security, into a single, uniquely named entry with a guided configuration wizard .

While specific components like Data Collectors, Broker VM applets, and Connectors are named explicitly when discussing their unique configuration workflows, they all fall under the foundational goal of ingesting data into Cortex Data Security.

### Why are different data sources and connectors necessary?

Cortex Data Security enables you to collect data across a vast and varied enterprise landscape. This necessitates distinct data source types and connectors designed for different environments and needs:

* **Connectors**: Streamline the onboarding of third-party SaaS services by grouping identity and data security capabilities into a single entry with a guided wizard.
* **Standard data collectors (API/Built-in)**: These are built-in functionalities primarily focused on ingesting raw logs and security events for core security analysis, parsing, and normalization.
* **Broker VM data collector applets**: These are modular applications installed on a local Broker VM virtual appliance, designed for on-premise data collection needs.
* **Cloud Service Provider (CSP) Onboarding**: These are specialized wizards for integrating cloud environments, such as AWS, Azure, GCP, and OCI, enabling streamlined setup for asset discovery, cloud posture security, and log collection.

### **Current UI and future direction**

Cortex Data Security is transitioning toward a unified ingestion experience. While different ingestion methods currently involve distinct workflows, the following table summarizes where to manage them:

| Data Source Type                       | Primary UI Location(s) for Configuration                                                              | Key Components                                                                                      |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Connectors                             | **Data Sources & Integrations** page (**Settings** → **Data Sources & Integrations** → **+ Add New**) | Unified wizard for multi-capability vendor integrations.                                            |
| Standard data collectors               | **Data Sources & Integrations** page (**Settings** → **Data Sources & Integrations** → **+ Add New**) | Built-in functionalities primarily focused on ingesting raw logs and security events, such as Okta. |
| CSP onboarding and standard collectors | **Data Sources & Integrations** page (**Settings** → **Data Sources & Integrations** → **+ Add New**) | Specialized wizards for integrating cloud environments, such as AWS, Azure, and GCP.                |
| Broker VM applets                      | **Broker VMs** page (Settings → Configurations → Data Broker → **Broker VMs**)                        | Specialized applications running on a Broker VM, such as DSPM Fileshare.                            |
