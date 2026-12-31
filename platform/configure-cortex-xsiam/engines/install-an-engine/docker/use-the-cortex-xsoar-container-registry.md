# Use the Cortex Container Registry
> Use the Cortex Container Registry for engine images.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/use-the-cortex-xsoar-container-registry, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/use-the-cortex-xsoar-container-registry, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/use-the-cortex-xsoar-container-registry, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/use-the-cortex-xsoar-container-registry, cortex-agentix/configure-cortex-agentix/engines/docker/use-the-cortex-xsoar-container-registry

By default, Cortex uses Docker Hub's public container registry. As an alternative to using Docker Hub, you can use the Cortex private container registry, which contains all Docker images that Cortex uses in integrations and automations. When you use the Cortex Container Registry, you can avoid limitations that Docker imposes on Docker Hub, for example rate limits. The registry is available at: **`xsoar-registry.pan.dev`**.

The Cortex Registry requires authentication using the following credentials:

* Username: Use the Customer Name. The customer name can be found at \<Your Username> → About.
*   Password: Use the License ID. To obtain the License ID, run the **`!GetLicenseID`** command, included in the **Common Scripts** content pack.

    The License ID starts and ends with the CUID string.

To pull Docker images from the Cortex Registry, verify the following base URLs are allowed in your firewall/proxy:

* **`https://xsoar-registry.pan.dev`**
* **`https://gcr.io`**

When using a custom Docker registry, including the Cortex Container Registry, you must include **`localhost`** when you create a custom Docker image. Examples:

* **`localhost.local/directory/container_name`**
* **`localhost/directory/container_name`**

1.  Authenticate to the Cortex Registry.

    * For Docker: **`echo "<LICENSE_ID>" | sudo -u demisto docker login -u "<LICENSE_CUSTOMER_NAME>" --password-stdin xsoar-registry.pan.dev`**
    * For Podman (Red Hat 8.x): **`echo "<LICENSE_ID>" | sudo su -s /bin/bash - demisto -c 'podman login -u "<LICENSE_CUSTOMER_NAME>" --password-stdin xsoar-registry.pan.dev'`**

    If you see an error such as **`Error saving credentials: mkdir /home/demisto: permission denied`**, the demisto user is either missing the home directory or the permissions on the directory are not valid.

    1. To verify the home directory assigned to the demisto user, run **`echo ~demisto`** to display the home directory, such as: **`/home/demisto`**.
    2.  To ensure the directory exists and has the correct permissions, run the following commands, using the directory from **`echo ~demisto`**:

        **`sudo mkdir -p /home/demisto`**

        **`sudo chown -R demisto:demisto /home/demisto`**
2. Test that the Cortex Registry is properly authenticated.
   * For Docker: **`sudo -u demisto docker pull xsoar-registry.pan.dev/demisto/python3:3.10.4.27798`**
   * For Podman (Red Hat 8.x): **`sudo su -s /bin/bash - demisto -c 'podman pull xsoar-registry.pan.dev/demisto/python3:3.10.4.27798'`**
3.  Apply the following configuration to the engine machine by adding to the JSON file:

    ```programlisting
    {
        "python.docker.registry": "xsoar-registry.pan.dev"
        }
    ```
4. Test a Docker based automation or integration that is set to run on the engine.

If you need to use external Docker images (images not available in the Cortex Registry and not part of the demisto org) in custom content, specify the full image name with the registry prefix in the automation or integration configuration. For example:

* docker.io/frolvlad/alpine-python2:latest
* registry.access.redhat.com/ubi8/python-38:latest
* myregistryhost:5000/myorg/myimage:version1.0
