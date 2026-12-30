# Docker

Path: Cortex Cloud Posture Management > Cases and issues > Investigation and response > Automation > Engines > Install an engine > Docker
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker
Products: cortex-cloud-posture, cortex-cloud
Summary: Install, configure, secure, and troubleshoot Docker for Cortex Cloud engines.
Docker is a software framework for building, running, and managing containers.

Here are the articles in this section:

* [Install Docker](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/install-docker)
* [Install Docker distribution for Red Hat](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/install-docker-distribution-for-red-hat)
* [Docker image security](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-image-security)
* [Docker FAQs](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-faqs)
* [Troubleshoot Docker Issues](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/troubleshoot-docker-issues)
* [Configure Docker pull rate limit](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/configure-docker-pull-rate-limit)
* [Change the Docker Installation folder](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/change-the-docker-installation-folder)
* [Docker hardening guide](https://cortex-docs.paloaltonetworks.com/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide)

> **Note:** This section is relevant when installing an engine.

Cortex Cloud maintains Docker images in the [Cortex Docker Hub organization](https://hub.docker.com/u/demisto/).

Each Python or PowerShell integration specifies its Docker image in its YAML file. If the image is not local, the engine downloads it from Docker Hub or the Cortex Container Registry. The integration then runs inside that container. For background information, see the [Docker documentation](https://docs.docker.com/) and [Using Docker](https://xsoar.pan.dev/docs/integrations/docker).

> **Note:** You can [download Docker images](https://xsoar.pan.dev/docs/reference/articles/download-packs-offline) with their content packs for offline installation.
