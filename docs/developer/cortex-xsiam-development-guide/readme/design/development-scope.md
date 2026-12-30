# Development scope

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Design > Development scope
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/design/development-scope
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for defining your content development scope.
Use your use case to determine the content items to create.

Create individual content items for internal use. You can also package one or more items in a content pack. Contributions are content packs submitted to Cortex XSIAM for review and approval. After approval, they are available in Marketplace for other users to install.

### Playbooks

An end-to-end use case usually requires one or more playbooks. Identify the process you want to automate, including its steps and decisions. These steps and decisions become playbook tasks. Browse Marketplace to check whether Cortex XSIAM already provides these building blocks.

You can include multiple playbooks in one content pack when they support a similar end-to-end use case. Create separate content packs for unrelated playbooks.

Playbooks can use sub-playbooks from the same or other content packs. Set dependencies as mandatory or optional. Select **Skip this branch if this script/playbook is unavailable** in the playbook task fields. The playbook then continues if the required script, playbook, or sub-playbook is unavailable.

Cortex XSIAM provides [generic playbooks](../../playbooks/generic-playbooks.md) for use as sub-playbooks.

### Integrations

Create an integration if:

* Your use case requires communication with a third-party system or application programming interface (API), and Marketplace does not provide an integration.
* You are a vendor who wants Cortex XSIAM to interact with your product or retrieve indicators from your threat intelligence feed.

Integrations provide external communication and support playbooks.

You can include multiple integrations in one content pack. In most cases, include one integration per content pack. Create a separate content pack for each third-party product.

### Data Model rules, issue fields, layouts, classifiers, mappers, and playbooks

If an integration fetches cases from a third-party system, the content pack often needs additional items.

*   Data model rules

    Map logs to a unified data model. The data model provides a consolidated schema across data sources and datasets. Use the default data model rules installed with content packs from Marketplace, or create custom rules.
*   Parsing rules

    Define patterns or regular expressions to identify and extract information from incoming data. For example, extract IP addresses, URLs, or file names.
*   Correlation rules

    Use the Cortex Query Language (XQL) engine to create scheduled correlation rules that analyze events across sources. These rules can trigger issues on a schedule, such as every specified number of minutes, daily, weekly, or at a custom time.
*   Issue fields

    Create issue fields for data specific to custom case types. Associate each field only with its case type. Prefix field names to show the association.
*   Layouts

    Add issue fields to issue layouts to show users the most relevant information.
*   Classifiers

    Create a classifier to assign incoming issues to an issue type in Cortex XSIAM.
*   Mapper

    A mapper defines how raw data from incoming issue JavaScript Object Notation (JSON) is mapped to issue fields.
*   Playbooks

    Associate playbooks with an issue type to run them automatically on incoming issues of that type. A playbook can enrich indicators or perform additional issue triage. For an example, see [Handle Hello World Alert](https://xsoar.pan.dev/docs/reference/playbooks/handle-hello-world-alert).

### Scripts (automations)

Scripts work with data in Cortex XSIAM. Integrations communicate with external APIs. Use scripts to transform or visualize data, or trigger playbooks when conditions occur. You do not need to identify every script early in the design process. As development progresses, you might identify a script needed to transform case data into a usable format.

### Dashboards & widgets

Create custom dashboards and widgets to visualize summarized and aggregated Cortex XSIAM data, such as cases, issues, and indicators. Dashboards are collections of customizable widgets that you can include in content packs.
