---
description: "Get started developing content for\_Cortex XSIAM."
tags:
  - cortex-xsiam
---

# Getting Started

This guide helps you create Cortex XSIAM content. You can create content for your own use, or contribute content to Marketplace that either you support or that is community-supported.

Playbooks, issue fields/layouts/rules, indicator fields/types/layouts, classifiers, mappers, widgets, and dashboards should be developed within the Cortex XSIAM tenant.

For integrations and scripts, when creating content to use within your instance of Cortex XSIAM or for contribution as a community-supported content pack, the tenant may be sufficient. For more complex development needs, or if you plan on contributing content as a partner-supported content pack or a modification to partner-supported content, we recommend using Visual Studio Code with the [Visual Studio Code extension](readme/content-development-environments/visual-studio-code-extension). If you work locally, we recommend installing the [Demisto SDK](readme/content-development-environments/demisto-sdk) to upload, download, and run code on Cortex XSIAM directly from your operating system shell. To develop content for contribution as a partner-supported content pack, or to submit modifications to partner-supported content packs, you must set up a [full development environment](readme/content-development-environments).

If you have questions or need support, contact us on the `#demisto-developers` channel on our [DFIR Slack community](https://start.paloaltonetworks.com/join-our-slack-community).

### Prerequisites and resources

Cortex XSIAM is a powerful platform with a rich set of features and customizations. We recommend following these steps before creating custom content:

1. Read and understand Cortex XSIAM. For more information, see [Learn about Cortex XSIAM](https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/AEIjuYE3RXcIfmuQnBbm/).
2. Read the [FAQs](readme/frequently-asked-questions).
3.  Understand your use case.

    What are you trying to achieve? What is the user story? What is the expected workflow? Are you creating a content pack or creating content for internal use?
4.  Development scope

    What content items do you need to develop? Content can include integrations, scripts, playbooks, dashboards, fields, layouts, classifiers, mappers, lists, and data modeling and parsing rules. In some cases, you may only need a playbook to achieve your goals. In other cases, you may need multiple content items.
5. Verify that you have an [active tenant](https://github.com/PaloAltoNetworks/cortex-documentation/tree/gitbook-release/guides/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/README.md).
6. If you plan to publish your content to Marketplace for other customers to use, read about the [contribution process](contributing-content) and the different tiers and support levels (for example, partner vs community support). Learn about best practices and requirements for content pack contributions.
7. Register for the [Learning Center](https://beacon.paloaltonetworks.com/student/catalog) and go through the Product Training.
8. Access the Palo Alto Networks [DFIR Slack community](https://start.paloaltonetworks.com/join-our-slack-community) and join the **`#demisto-developers`** channel.
9. If you are integrating with an external API, verify that you have API or SDK access to the product or solution you want to integrate with.
10. (Optional) Install the [Demisto SDK](https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/nozw5MT5S8KZD2eF8roV/).

    The Demisto SDK is a command-line tool that can be used to upload, download, validate, and run code on Cortex XSIAM directly from your command line. The Demisto SDK offers a Python library and CLI designed to aid the development process, validate entities, and assist in the interaction between your development setup and Cortex XSIAM. You can use the Demisto SDK with the built-in IDE or with a full development environment.
11. (Optional) Install the Video Studio Code extension to develop integrations and scripts.

### Development, documentation, and contributions

Use these resources to develop, document, and contribute content:

* **Development**
  * **Integrations and scripts:** Review integration structures, code conventions, data centralization, intelligent stitching, analytics-based detection, alert and incident management, scripts, generic commands, and reputation scores. Write and test your code.
  * **Playbooks:** Learn about playbook design, conventions, and generic playbooks. For more information, see [Playbooks](playbooks).
  * **Lists:** Learn how to download a list from Cortex XSIAM and include it in your content pack.
  * **Issues:** Learn how to create issue fields, layouts, rules, classifiers, and mappers.
  * **Data modeling, parsing, and correlation:** Learn how to create parsing, data modeling, and correlation rules. These rules map events and logs to a unified data model. The data model provides a consolidated schema and a simpler way to interact with data from any source or dataset. To familiarize yourself with the schema, see [Cortex XSIAM Data Model Schema](https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/HVBaxKOW1b6qcIQ6iMBh/).
  * **Indicators:** Learn how to create indicator fields and layouts. Learn how Cortex XSIAM extracts domains and URLs, and how to create and use relationships.
* **Documentation:** Learn documentation best practices and Marketplace contribution requirements.
* **Contributions:** Learn Marketplace contribution requirements.
