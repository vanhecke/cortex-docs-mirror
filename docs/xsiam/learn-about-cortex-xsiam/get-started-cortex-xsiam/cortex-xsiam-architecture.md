# Cortex XSIAM architecture

Path: Cortex XSIAM Documentation > Learn about Cortex XSIAM > Get started with Cortex XSIAM > Cortex XSIAM architecture
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/learn-about-cortex-xsiam/get-started-cortex-xsiam/cortex-xsiam-architecture
Products: cortex-xsiam, architecture
Summary: Explore the Cortex XSIAM architecture, including SIEM, XDR, SOAR, cloud security, XDL data ingestion, and Broker VM.
### Cortex XSIAM architecture overview

Cortex XSIAM unifies endpoint, network, cloud, identity, and third-party security data. Its architecture combines AI-driven detection, investigation, and response with centralized data ingestion, normalization, and automation.

[image: Cortex XSIAM architecture showing core security capabilities and Cortex Extended Data Lake]

### Core Cortex XSIAM capabilities

* Cortex XSIAM includes:
  * **SIEM** (security information and event management)
  * **EDR/XDR** (endpoint and extended detection and response)
  * **CDR** (cloud detection and response), including Cloud Posture and Cloud Runtime Security
  * **NDR** (network detection and response)
  * **SOAR** (security orchestration, automation, and response)

### Cortex Extended Data Lake (XDL)

*   Cortex Extended Data Lake (XDL) provides unified data normalization, AI, and automation. It centralizes security telemetry as a single, intelligent source of truth, including:

**Endpoint**
- Description: Cortex XDR agents forward all data directly to Cortex XDL. This data is accessible for query and investigation within Cortex XSIAM.
When a Cortex XDR agent detects an unknown sample (an attempt to run a macro, DLL, or executable file), Cortex XSIAM can automatically forward the sample for WildFire analysis. WildFire Cloud Service identifies previously unknown malware and generates signatures that Palo Alto Networks firewalls and Cortex XSIAM can use to detect and block that malware.
Based on the properties, behaviors, and activities the sample displays when analyzed and executed in the WildFire sandbox, WildFire determines whether the sample is benign, grayware, phishing, or malicious. WildFire then generates signatures to recognize the newly discovered malware and makes the latest signatures globally available every five minutes.
 |
    | Network & SASE                | Centralizes logs from Palo Alto Networks sources. It utilizes the Strata Logging Service to ingest and normalize network logs from Next-Generation Firewalls (NGFW) and Prisma Access.
> **Note:**
> If you plan to stream data from a Strata Logging Service instance, it must reside in the same region as your Cortex XSIAM tenant.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
    | Cloud, Apps & CI/CD           | Provides comprehensive visibility across your cloud infrastructure, version control systems (VCS), and delivery pipelines to detect risks, such as exposed secrets, Software Composition Analysis (SCA) vulnerabilities, and IaC misconfigurations.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
    | Identity                      | Consumes data from identity sources that connect to the Cloud Identity Engine, which provides the necessary Active Directory or Okta context for User/Entity Behavior Analytics (UEBA).
The Cloud Identity Engine (CIE) enables Palo Alto Networks cloud-based applications to use computer, user, and group attributes from your organization’s directories for security policies and endpoint management. This cloud-based service synchronizes attribute data from various sources, including On-prem directories like Active Directory and cloud-based directories such as Microsoft Entra ID, Okta, and Google Cloud Identity.
The Cortex XSIAM tenant and the CIE must be deployed in the same region.
                                                                                                                                                               |
    | Vulnerabilities and exposures | ASM performs DNS lookups and scans hosts to identify security flaws before they can be exploited. The intelligence gathered from these lookups and scans is transformed into actionable data, such as vulnerabilities and exposures.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | Open ecosystem (any source)   | Facilitates the ingestion of third-party security and management vendor telemetry, custom logs, and external alerts from any environment. These sources are integrated into Cortex XDL using an HTTP Log Collector or through the Broker VM, which runs specialized applets for Syslog, Database, CSV, Kafka, and FTP collection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

### Extended Cortex XSIAM capabilities

You can extend Cortex XSIAM with capabilities such as:

* ITDR (Identity Threat Detection and Response) for domain controller protection
* Threat Intelligence Platform (TIP)
* Attack Surface Management (ASM)
* Email Advanced Security
* Exposure Management

### Cortex Agentic Assistant

Cortex Agentic Assistant uses AI agents to plan, reason, and investigate complex threats. Examples include cloud identity theft and container breaches.

### Cortex XSIAM ecosystem

This diagram shows Cortex XSIAM as a central security operations platform. It connects diverse data sources and proactive security functions.

<figure>[image: Cortex XSIAM ecosystem connecting security data sources, XDL, and proactive security functions]<figcaption>Cortex XSIAM ecosystem architecture.
</figcaption></figure>

### Broker VM architecture and data collection

Broker VM is a secure on-premises gateway for Cortex XSIAM data ingestion. It centralizes collection from security devices that cannot send data directly to the cloud. It also provides a secure proxy for agents and collectors in restricted or air-gapped networks. Specialized applets collect different data types and ingest them into Cortex XDL.

<figure>[image: Cortex XSIAM Broker VM architecture for secure on-premises data collection]<figcaption>Broker VM data collection architecture.
</figcaption></figure>
