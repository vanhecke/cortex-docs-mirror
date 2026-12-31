# Change the Docker image in an integration or script
> Change Docker images used by Cortex integrations and scripts.
Applies to: XSIAM CLOUD-PM
src: cortex-xsiam/configure-cortex-xsiam/automations/scripts/change-the-docker-image-in-an-integration-or-script, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/scripts/change-the-docker-image-in-an-integration-or-script

Docker enables you to run scripts and integrations from an image in a controlled environment that isolates and safeguards the tenant. It also simplifies environment setup by packaging dependencies and configurations within an image, ensuring consistent execution across different systems. By default, Cortex pulls images from the `Demisto` Docker image registry in GitHub, which are used in scripts and integrations as needed. Cortex integrations and scripts have the relevant Docker image already selected. For example, the Rasterize integration uses the `demisto/python.3.3.11.9.1079` Docker image.

[only XSIAM]

**Note:**
**NOTE:**

You also have the option of pulling Docker images from a private authenticated image registry. For more information, see [Pull Docker images from a private image registry](change-the-docker-image-in-an-integration-or-script/pull-docker-images-from-a-private-image-registry.md).

[/only]

You may want to select a different Docker image for your integration or script. In Cortex, you can select a different Docker image from a dropdown that is pulled from the `Demisto` Docker image registry. In GitHub, the [dockerfiles-info branch](https://github.com/demisto/dockerfiles-info/tree/master) contains information about each image to help you find one that is relevant.

**Note:**
You can access publicly available Docker images from the Cortex tenant even if there is no external connection to the `Demisto` registry, for example, if due to firewall constraints, your engine cannot access the `Demisto` registry.

[only CLOUD-PM]

Change the Docker image for a script

[/only]

1. Edit the script.
2.  Under ADVANCED, in the Docker image name field, click X to clear the current selection and then select a Docker image name from the dropdown menu.

    For more information about changing the Docker image for a script, see the Advanced tab in [Create a script](create-a-script.md).
3. Save your changes.

### Change the Docker image for an integration

1.  Navigate to Settings → Data Sources & Integrations, find and select your integration and edit the integration’s source.

    For an out-of-the-box content pack integration, you first need to duplicate the integration to edit it.
2. In the Integration Settings, expand the Script section.
3.  Click X to clear the current selection and select a Docker image name from the dropdown menu.

    For more information about changing the Docker image, see the Advanced tab in [Create a script](create-a-script.md).
4. Save your changes.
