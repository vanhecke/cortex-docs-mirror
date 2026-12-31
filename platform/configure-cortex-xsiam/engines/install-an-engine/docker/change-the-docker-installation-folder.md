# Change the Docker Installation folder
> Change the Docker installation folder on hosts running Cortex engines.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/change-the-docker-installation-folder, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/change-the-docker-installation-folder, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/change-the-docker-installation-folder, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/change-the-docker-installation-folder, cortex-agentix/configure-cortex-agentix/engines/docker/change-the-docker-installation-folder

[only XSIAM]

The `/var/lib/docker/` folder is the default Docker folder for Ubuntu, Fedora, and Debian in a standard engine installation, used to store container images and logs.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

The **`/var/lib/docker/`** folder is the default Docker folder for Ubuntu, Fedora, and Deblan in a standard engine installation, used to store container images and logs.

[/only]

To change the Docker folder:

1.  Stop the Docker daemon.

    `sudo service docker stop`
2.  Create a file called **`daemon.json`** under the **`/etc/docker`** directory with the following content:

[only XSIAM AGENTIX]

    ```json
    {
            "data-root": "<path to your Docker folder>"
      }
    ```
3.  Copy the current data directory to the new one.

    `sudo rsync -aP /var/lib/docker/ <path to your Docker folder>`
4.  Rename the old Docker directory.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    ```
    {
            "data-root": "<path to your Docker folder>"
      }
    ```
3.  Copy the current data directory to the new one.

    **`sudo rsync -aP /var/lib/docker/ <path to your Docker folder>`**
4.  Rename the old docker directory.

[/only]

    `sudo mv /var/lib/docker /var/lib/docker.bkp`
5.  After confirming that the change was successful, you can remove the backup file.

    `sudo rm -rf /var/lib/docker.bkp`
6.  Start the Docker daemon.

    `sudo service docker start`
