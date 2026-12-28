---
description: Learn about supported container registry integrations in Cortex Cloud
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Supported container registry integrations

Container Registry scanning supports both managed cloud registries and third-party registry integrations, allowing you to monitor container images across various environments.

**Managed Cloud Registries**

The container registry scanner automatically detects and scans container registries and images within your onboarded cloud accounts. Supported registries include:

* Amazon Elastic Container Registry (ECR)
* Azure Container Registry (ACR)
* Google Artifact Registry (GAR)
* Oracle Cloud Infrastructure (OCI) Artifact Registry

For more details, see [configure registry scanning for cloud accounts](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/registry-scanning/configure-registry-scanning-for-cloud-accounts).

**Third-Party Integrations**

The container registry scanner supports agentless scanning of container images by direct integration with various third-party registries, independent of the cloud account onboarding process. These integrations include a streamlined, user-friendly connector configuration experience for the following:

* [Docker Hub](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-hub-registry)
* [Docker V2 compliant registries](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker/connect-docker-v2-compliant-container-registry)
* [GitLab Container Registry](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/gitlab/connect-gitlab-container-registry)
* [Harbor Registry](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/harbor/connect-harbor-registry)
* [JFrog Container Registry](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/jfrog/connect-jfrog-container-registry)
* [Sonatype Nexus Repository Manager](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/sonatype-nexus-registry/connect-sonatype-nexus-registry)

Cortex Cloud also scans images in the Red Hat OpenShift integrated container registry. Because this registry runs inside your cluster, scans are performed in-cluster through the Kubernetes connector. For more details, see [OpenShift container registry](https://app.gitbook.com/s/SqNMu2K0VWh4WXps5pCW/onboard-and-configure/mirror-connector-images-to-a-private-registry/openshift-container-registry).
