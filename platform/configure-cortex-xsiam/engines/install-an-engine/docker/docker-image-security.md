# Docker image security
> Secure and harden Docker images and containers used by Cortex engines.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/docker-image-security, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-image-security, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-image-security, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-image-security, cortex-agentix/configure-cortex-agentix/engines/docker/docker-image-security

[only XSIAM XDR CLOUD-RT AGENTIX]

The project that contains the source Dockerfiles used to build the images and the accompanying files is fully open source and [available for review](https://github.com/demisto/dockerfiles). Cortex uses the secure Docker Hub registry for its [Docker images](https://hub.docker.com/u/demisto). However, in an Engine environment, you can also use the [PANW registry](use-the-cortex-xsoar-container-registry.md). You can view the Docker trust information for each image at the [image info branch](https://github.com/demisto/dockerfiles-info/blob/master/README.md).

[/only]

[only CLOUD-PM]

The project that contains the source Dockerfiles used to build the images and the accompanying files is fully open source and [available for review](https://github.com/demisto/dockerfiles). Cortex Cloud uses the secure Docker Hub registry for its [Docker images](https://hub.docker.com/u/demisto). However, in an Engine environment, you can also use the PANW registry. You can view the Docker trust information for each image at the [image info branch](https://github.com/demisto/dockerfiles-info/blob/master/README.md).

[/only]

### Image signature verification

Cortex is transitioning from Docker Content Trust (DCT) to Cosign for image signature verification. Support for DCT (based on Notary v1) will end on December 8, 2026. After this date, images will be signed exclusively with Cosign.

[only XSIAM]

To ensure images are authentic and untampered with, switch to the Cosign workflow before the deprecation date. Unlike DCT, which runs as part of a docker pull command, Cosign requires a manual verification step before pulling the image.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

To ensure images are authentic and untampered with, you must switch to the Cosign workflow before the deprecation date. Unlike DCT, which runs as part of a docker pull command, Cosign requires a manual verification step before pulling the image.

[/only]

**Verification process**

1. Install Cosign: Ensure the Cosign binary is installed in your environment.
2. Get the public key: Save the[Cortex Cosign public key](https://xsoar.pan.dev/docs/integrations/dockerimage-signature#get-the-public-key) as a file named cosign.pub.
3. Verify the image: Run the verification command before pulling. Note that signatures are stored in a sibling repository (for example, demisto/sig-python3 for the demisto/python3 image).

[only XSIAM]

Example command\
`COSIGN_REPOSITORY=demisto/sig-python3 cosign verify --key cosign.pub --insecure-ignore-tlog=true demisto/python3:<tag>`

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Example command\
COSIGN\_REPOSITORY=demisto/sig-python3 cosign verify --key cosign.pub --insecure-ignore-tlog=true demisto/python3:\<tag>

[/only]

[only AGENTIX]

Example command\
`COSIGN_REPOSITORY=demisto/sig-python3 cosign verify --key cosign.pub --insecure-ignore-tlog=true demisto/python3:<tag>`

[/only]

For more information, see [Docker Image Signature](https://xsoar.pan.dev/docs/integrations/dockerimage-signature).

### Vulnerability management

We automatically update our open-source Docker images and their accompanying dependencies (OS and Python). Examples of automatic updates can be viewed on [GitHub](https://github.com/demisto/dockerfiles/pull/700).

We maintain Docker image information, which includes information on Python packages, OS packages, and image metadata for all our Docker images. [Data image information](https://github.com/demisto/dockerfiles-info/blob/master/README.md) is updated nightly.

All of our images are continuously scanned using Cortex for known and newly published vulnerabilities, in two scenarios:

* Every new image and every new version of an image, are scanned before publishing to our public registries, as part of our CI/CD process.
* All existing images are continuously scanned to check whether new vulnerabilities have been published and now exist in those images.

We evaluate all critical/high findings and actively work to prevent and mitigate security vulnerabilities.

[only XSIAM AGENTIX]

Cortex ensures container images are fully patched and do not contain unnecessary packages. Patches and dependencies are applied automatically via our open-source Dockerfile build project.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Cortex ensures container images are fully patched and do not contain unnecessary packages. Patches and dependencies are applied automatically via our open-source Docker file build project.

[/only]

### **Response prioritization**

[only XSIAM AGENTIX]

We remediate any critical and high-level vulnerabilities, irrespective of who found them. Issues may be discovered by external researchers, found during internal testing, encountered by customers or reported by other organizations and vendors.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

We remediate any critical and high level vulnerabilities, irrespective of who found them. Issues may be discovered by external researchers, found during internal testing, encountered by customers or reported by other organizations and vendors.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

Any vulnerability with a possible exploitation against our images would be responded to with utmost urgency. If we conclude that there is a risk for our customers we will issue an advisory with recommended actions and mitigations. Advisories are published at: [https://security.paloaltonetworks.com/](https://security.paloaltonetworks.com/).

[/only]

[only AGENTIX]

Any vulnerability with a possible exploitation against our images would be responded to with utmost urgency. If we conclude that there is a risk to you, we issue an advisory with recommended actions and mitigations. Advisories are published at: [https://security.paloaltonetworks.com/](https://security.paloaltonetworks.com/).

[/only]

In each release (every 3 months), we publish a new version of our content, which will use the latest and most secure versions of our images.

### **Troubleshooting**

* Purge old and unused images periodically.
* If you scanned the Docker images locally, and found some critical CVE’s - Make sure you use the latest version of the pack, as it should have the latest version of the image. In addition, purge the old and unused images with vulnerabilities.
