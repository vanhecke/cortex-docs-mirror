# Configure registry scanning for third party integrations

Path: Cortex Cloud Runtime Security > Registry Scanning > Configure registry scanning for third party integrations
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/registry-scanning/configure-registry-scanning-for-third-party-integrations
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn how to configure Cortex Cloud to scan container registries in third-party integrations
The container registry scanner supports agentless scanning of container images through direct integration with third-party registries. This integration is independent of the cloud account onboarding process.

> **Warning:** **Limitation:** Registry scanning supports container images up to **80 GB** in size. Successful scanning of images larger than 80 GB is not guaranteed.

To add a container registry connector:

1. Go to **Settings > Data Sources & Integrations**.
2. Click **+ Add New**. The **Add Data Sources or Integrations** page opens.
3. In the search bar, enter the name of the data source, or click **Show More** and select **Container Registries**.
4. Select the connector you want to add.

For information about creating and managing container registry connectors, see:

* [Docker Hub](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-hub-registry.md)
* [Docker V2 compliant registries](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry.md)
* [GitLab Container Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry.md)
* [Harbor Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/harbor/connect-harbor-registry.md)
* [JFrog Container Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/jfrog/connect-jfrog-container-registry.md)
* ​OpenShift container registry
* [Sonatype Nexus Repository Manager](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/sonatype-nexus-registry/connect-sonatype-nexus-registry.md)
