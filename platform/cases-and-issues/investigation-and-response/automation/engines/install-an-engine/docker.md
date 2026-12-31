# Docker
> Install, configure, secure, and troubleshoot Docker for Cortex engines.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/docker.md`; XDR AGENTIX `../../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/docker.md`; XSIAM `../../../../../configure-cortex-xsiam/engines/install-an-engine/docker.md`
src: cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker

Docker is a software framework for building, running, and managing containers.

[only CLOUD-PM]

Here are the articles in this section:

* Install Docker
* Install Docker distribution for Red Hat
* Docker image security
* Docker FAQs
* Troubleshoot Docker Issues
* Configure Docker pull rate limit
* Change the Docker Installation folder
* Docker hardening guide

[/only]

**Note:**
This section is relevant when installing an engine.

Cortex maintains Docker images in the [Cortex Docker Hub organization](https://hub.docker.com/u/demisto/).

Each Python or PowerShell integration specifies its Docker image in its YAML file. If the image is not local, the engine downloads it from Docker Hub or the Cortex Container Registry. The integration then runs inside that container. For background information, see the [Docker documentation](https://docs.docker.com/) and [Using Docker](https://xsoar.pan.dev/docs/integrations/docker).

**Note:**
You can [download Docker images](https://xsoar.pan.dev/docs/reference/articles/download-packs-offline) with their content packs for offline installation.
