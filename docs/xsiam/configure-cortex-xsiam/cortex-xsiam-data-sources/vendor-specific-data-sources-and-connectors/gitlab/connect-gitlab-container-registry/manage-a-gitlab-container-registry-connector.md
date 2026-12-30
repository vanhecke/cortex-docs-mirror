# Manage a GitLab Container Registry connector

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > GitLab > Connect GitLab container registry > Manage a GitLab Container Registry connector
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/gitlab/connect-gitlab-container-registry/manage-a-gitlab-container-registry-connector
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry/manage-a-gitlab-container-registry-connector
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry/manage-a-gitlab-container-registry-connector
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Manage the GitLab Container Registry connector in Cortex XSIAM.

After you add a GitLab Container Registry connector, you can modify the connector settings and configure the scanning scope to control which images are scanned in the connected registry.

To manage the connector, follow these steps:

1. Navigate to **Settings → Data Sources & Integrations**.
2. Find the **GitLab Container Registry** data source from the list of data sources, or use the filter to search.
3.  Select the **GitLab Container Registry** row. A pane opens with a list of integration instances and their details.

    You can create a new instance by selecting **Add Instance** following the [onboarding wizard]() to define the settings.
4.  Right click an instance to perform actions on it as follows:

| Action | Instructions |
| --- | --- |
| **Edit** | Edit the **GitLab** instance. &gt; **Note:** &gt; Note- If you selected **Scan with Broker VM** mode, you can't change to a different scan mode (such as **Cloud Discovery** or **Scan with Outpost**) when you edit the instance. &gt; - When editing an instance configured for **Scan with Broker VM,** you must re-enter your authentication credentials, including **Username**, **Password**, and **CA certificate**. |
| **Exclude/Include images** | Define conditions to automatically exclude or include specific images while scanning. Conditions can be based on **Repository** or **Tags**. These conditions apply automatically to newly discovered images in the account. |
| **Delete** | Removes the connector. |
| **Disable** | Stops image scanning for the connector without deleting it. |
