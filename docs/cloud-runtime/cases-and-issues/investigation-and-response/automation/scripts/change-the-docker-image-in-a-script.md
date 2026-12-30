# Change the Docker image in a script

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Scripts > Change the Docker image in a script
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/scripts/change-the-docker-image-in-a-script
Products: cortex-cloud, cortex-cloud-runtime
Summary: Configure the Docker image used by a script.
**Change the Docker image in a script**

Docker enables you to run scripts from an image in a controlled environment that isolates and safeguards the tenant. It also simplifies environment setup by packaging dependencies and configurations within an image, ensuring consistent execution across different systems. By default, Cortex Cloud pulls images from the `Demisto` Docker image registry in GitHub, which are used in scripts as needed. Cortex Cloud scripts have the relevant Docker image already selected.

You may want to select a different Docker image for your script. In Cortex Cloud, you can select a different Docker image from a dropdown that is pulled from the `Demisto` Docker image registry. In GitHub, the [dockerfiles-info branch](https://github.com/demisto/dockerfiles-info/tree/master) contains information about each image to help you find one that is relevant.

Change the Docker image for a script

1. Edit the script.
2.  Under ADVANCED, in the Docker image name field, click X to clear the current selection and then select a Docker image name from the dropdown menu.

    For more information about changing the Docker image for a script, see the Advanced tab in Create a script.
3. Save your changes.
