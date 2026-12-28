---
description: Manage the Docker V2-compliant registry connector in Cortex Cloud.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Manage a Docker V2 connector

After you add a Docker V2 connector, you can modify the connector settings and configure the scanning scope to control which images are scanned in the connected registry.

To manage the connector, follow these steps:

1. Navigate to **Settings → Data Sources & Integrations**.
2. Find the **Docker V2** data source from the list of data sources, or filter to search.
3.  Select the **Docker V2** row. A pane opens with a list of integration instances and their details.

    You can create a new instance by selecting **Add Instance** and following the [onboarding wizard](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/docker/connect-docker-v2-compliant-container-registry) to define the settings.
4.  Right click an instance to perform actions on it as follows:

    | Action                     | Instructions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
    | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | **Edit**                   | <p>Edit the Docker V2 instance.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h4>Note</h4><ul><li>If you selected <strong>Scan with Broker VM</strong> mode, you can't change to a different scan mode (such as <strong>Cloud Discovery</strong> or <strong>Scan with Outpost</strong>) when you edit the instance.</li><li>When editing an instance configured for <strong>Scan with Broker VM,</strong> you must re-enter your authentication credentials, including <strong>Username</strong>, <strong>Password</strong>, and <strong>CA certificate</strong>.</li></ul></div> |
    | **Exclude/Include images** | Define conditions to automatically exclude or include specific images while scanning. Conditions can be based on **Repository** or **Tags**. These conditions apply automatically to newly discovered images in the account.                                                                                                                                                                                                                                                                                                                                                                                               |
    | **Delete**                 | Removes the connector.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
    | **Disable**                | Stops image scanning for the connector without deleting it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
