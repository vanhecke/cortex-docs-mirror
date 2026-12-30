# Integration design

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Design > Integration design
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/design/integration-design
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for designing reliable, documented integrations.
Integrations communicate with third-party application programming interfaces (APIs). If you contribute an integration to Marketplace, follow the [design best practices](design-best-practices.md). Marketplace integrations must function correctly, include complete documentation, and work with related content.

When designing an integration, consider the following questions:

* Which product or API are you integrating with?
* Which product category does it belong to? See the list of approved [product categories](https://github.com/demisto/content/blob/master/Tests/Marketplace/approved_categories.json).
* Which product versions will you support?
* How does authentication work?
* Will your integration fetch alerts? If so, which source entities, such as alerts, events, messages, warnings, or logs, map to Cortex XSIAM issues? What is the entity lifecycle? Are entities static or updated over time?
* What is the maximum number of new alerts this product can generate in a busy production environment?
* Do any API calls take longer than 5–10 seconds to respond?
* Does the product provide indicator feeds?
* Does the product provide reputation information for indicators of compromise (IOCs)?

### Additional considerations

* Follow the code conventions to simplify implementation and review.
  * [Python](../../integrations-and-scripts/developing/python-code-conventions.md)
  * [PowerShell](../../integrations-and-scripts/developing/powershell.md)
* Integrations run in [Docker](../../integrations-and-scripts/developing/using-docker.md) containers. Cortex XSIAM provides generic images with current Python and PowerShell versions and a small set of libraries. For additional libraries, review the [Dockerfiles](https://github.com/demisto/dockerfiles) repository on GitHub for a suitable image. If none is suitable, create and [contribute](https://github.com/demisto/dockerfiles/blob/master/README.md) a Docker image. Specify the Docker image in the integration YAML file.
* Build feed integrations to collect indicator batches from threat intelligence feeds. For more information, see [Feed Integrations](../../integrations-and-scripts/advanced-topics/feed-integrations.md).
* Use the [integration cache](../../integrations-and-scripts/advanced-topics/integration-cache.md) to store integration-specific data, such as time-limited JSON Web Tokens (JWTs) for authentication.
