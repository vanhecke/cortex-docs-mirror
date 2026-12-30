# Autonomous playbooks

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Automation > Autonomous playbooks
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/autonomous-playbooks
Products: cortex-xdr
Summary: Use Cortex XDR autonomous playbooks for managed security automation and response.
The Autonomous Playbooks feature provides fully managed security automation that operates with minimal user intervention. By leveraging Palo Alto Networks' deep security knowledge, autonomous playbooks deliver highly accurate conclusions and precise logic through a new, streamlined interface that displays only the essential tasks you need to see.

> **Note:** This feature is enabled by default for all new tenants created on or after October 19th, 2026. For tenants created before October 19th, 2026, you can enable the feature in **Settings** → **Configurations** → **Automation** → **Autonomous Playbooks**.

The system automatically updates and maintains all autonomous playbooks and related automation rules, eliminating the need for your team to manually configure or manage complex playbook logic. As new autonomous playbooks and autonomous automation rules are released, the new content is automatically added to your environment.

The scope of autonomous playbooks and autonomous automation rules is Cortex Analytics issues and is currently limited to the following domains:

* Single Sign On (SSO)
* Azure
* ITDR
* Active Directory
* Active Directory Certificate Services (ADCS)
* SaaS
* Microsoft Exchange
* Google Workspace
* Windows EDR
* NDR
* MacOS EDR
* Linux EDR
* Microsoft Teams
* CDR
* AWS
* GCP

> **Note:** Autonomous playbooks are limited to 100 autonomous playbooks runs per hour. If this limit is exceeded, you may experience delays in execution.
