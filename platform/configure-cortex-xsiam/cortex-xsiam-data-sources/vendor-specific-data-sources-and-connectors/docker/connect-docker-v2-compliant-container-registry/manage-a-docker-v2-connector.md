# Manage a Docker V2 connector
> Manage the Docker V2-compliant registry connector in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/docker/connect-docker-v2-compliant-container-registry/manage-a-docker-v2-connector, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry/manage-a-docker-v2-connector, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry/manage-a-docker-v2-connector

After you add a Docker V2 connector, you can modify the connector settings and configure the scanning scope to control which images are scanned in the connected registry.

To manage the connector, follow these steps:

1. Navigate to **Settings → Data Sources & Integrations**.
2. Find the **Docker V2** data source from the list of data sources, or filter to search.
3.  Select the **Docker V2** row. A pane opens with a list of integration instances and their details.

[only XSIAM CLOUD-RT]

    You can create a new instance by selecting **Add Instance** and following the onboarding wizard to define the settings.
4.  Right click an instance to perform actions on it as follows:

[/only]

[only CLOUD-PM]

    You can create a new instance by selecting **Add Instance** and following the [onboarding wizard](../connect-docker-v2-compliant-container-registry.md) to define the settings.
4.  Right click an instance to perform actions on it as follows:

[/only]

| Action | Instructions |
|---|---|
| **Edit** | Edit the Docker V2 instance.

#### Note

- If you selected **Scan with Broker VM** mode, you can't change to a different scan mode (such as **Cloud Discovery** or **Scan with Outpost**) when you edit the instance.

- When editing an instance configured for **Scan with Broker VM,** you must re-enter your authentication credentials, including **Username**, **Password**, and **CA certificate**.

|
| **Exclude/Include images** | Define conditions to automatically exclude or include specific images while scanning. Conditions can be based on **Repository** or **Tags**. These conditions apply automatically to newly discovered images in the account. |
| **Delete** | Removes the connector. |
| **Disable** | Stops image scanning for the connector without deleting it. |
