---
description: >-
  Learn how to configure Cortex Cloud to scan container registries in
  third-party integrations
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Configure registry scanning for third party integrations

The container registry scanner supports agentless scanning of container images through direct integration with third-party registries. This integration is independent of the cloud account onboarding process.

{% hint style="warning" %}
**Limitation:** Registry scanning supports container images up to **80 GB** in size. Successful scanning of images larger than 80 GB is not guaranteed.
{% endhint %}

To add a container registry connector:

1. Go to **Settings > Data Sources & Integrations**.
2. Click **+ Add New**. The **Add Data Sources or Integrations** page opens.
3. In the search bar, enter the name of the data source, or click **Show More** and select **Container Registries**.
4. Select the connector you want to add.

For information about creating and managing container registry connectors, see:

* [Docker Hub](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-hub-registry)
* [Docker V2 compliant registries](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry)
* [GitLab Container Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry)
* [Harbor Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/harbor/connect-harbor-registry)
* [JFrog Container Registry](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/jfrog/connect-jfrog-container-registry)
* ​[OpenShift container registry](https://app.gitbook.com/s/SqNMu2K0VWh4WXps5pCW/onboard-and-configure/mirror-connector-images-to-a-private-registry/openshift-container-registry)
* [Sonatype Nexus Repository Manager](../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/sonatype-nexus-registry/connect-sonatype-nexus-registry)
