# Design

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Design
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/design
Products: cortex-xsiam
Summary: Cortex XSIAM design guidance for content and Marketplace packs.
Cortex XSIAM includes out-of-the-box content for most use cases. You can also create custom content to meet specific needs. Create individual content items, such as playbooks and integrations, for internal use. You can also create content packs for contribution to Marketplace.

Content packs contain one or more content items. They package predefined configurations, such as parsers, rules, and dashboards, to integrate data sources. These configurations improve security threat identification and analysis. All content contributed to Marketplace must be part of a content pack.

Before you create a content pack for contribution, define your goals and review the design guidelines. A careful design process helps you meet your use case. It also helps the components in your content pack work together correctly.

During the design process:

* Define your use case.
* Identify the components needed for your use case, such as playbooks, integrations, and incident fields. Identify content you can reuse from existing content packs.
* Review [Documentation best practices](../documentation/documentation-best-practices.md).

You do not need to complete the entire design before you begin coding. Return to the design stage throughout development. Confirm that you still meet your use case, account for component changes, and follow best practices.
