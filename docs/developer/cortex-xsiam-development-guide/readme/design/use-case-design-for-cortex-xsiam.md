# Use Case Design for Cortex XSIAM

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Design > Use Case Design for Cortex XSIAM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/design/use-case-design-for-cortex-xsiam
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for designing efficient incident investigation workflows.
When designing your use case, consider how you create issues, enrich data, and respond to issues.

* **Issue creation:** Fetch issues from external application programming interfaces (APIs) or send them to Cortex XSIAM through representational state transfer (REST) APIs or email. You can also create custom layouts that help security operations center (SOC) analysts focus on relevant information.
* **Data enrichment:** Cortex XSIAM automatically collects additional data from sources such as directories and databases. This data gives analysts the context needed to determine priority and impact.
* **Issue response:** Responses can range from closing a false positive to running complex playbooks. Playbooks can automate or partially automate remediation across your IT infrastructure, including blocking, quarantining, notifying users, collecting data, forensic analysis, and reporting.

When you design a content pack, start with user stories. Define a successful outcome for users. Identify ways to improve the case workflow and reduce investigation time and resources. Consider these questions:

* Do you want to create an end-to-end use case that includes all of the phases of issue creation, data enrichment, and case response?
* Do you want Cortex XSIAM to consume issues from a new product?
* Do you want to provide enrichment from a data or reputation source that content does not already support?
* Do you want to automatically fetch indicators of compromise (IOCs) from a third-party platform into Cortex XSIAM?
* Do you want to map a third-party product API to Cortex XSIAM to automate actions?
* Do you want to create playbooks that automate a response workflow across multiple security products?
* Are there time-consuming manual tasks in your products or security department that could be automated?

Consider these example use cases:

* A SOC team wants to add a new issue source from a security product that Marketplace does not support. A direct integration can be easier to consume than a security information and event management (SIEM) integration. It can also provide a better user experience for analysts.
* A SOC team wants Cortex XSIAM to automatically provide IOC reputation information from an unsupported threat intelligence source.
* A SOC team wants to integrate an existing IT solution, such as a configuration management database (CMDB), instant messaging platform, or database, to exchange data automatically with Cortex XSIAM.
* A SOC team wants to automatically trigger actions on a third-party security product that Marketplace does not support.

You can also view more [use cases](../../documentation/content-pack-metadata-file.md) across a variety of product categories.

If you are a third-party security vendor, consider how Cortex XSIAM can use your product's unique capabilities to support joint customers. Do not limit the use case to your existing APIs during the design phase. Technology partners sometimes implement new platform APIs to improve automation and integration with Cortex XSIAM.
