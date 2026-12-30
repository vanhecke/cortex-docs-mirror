# Change the Container storage

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Install an engine > Podman > Change the Container storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman/change-the-container-storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman/change-the-container-storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/podman/change-the-container-storage
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Configure Podman container storage for an engine.

By default, Podman uses the **`$HOME/.local/share/containers/storage`** directory. To use a different directory for container storage, edit the [Podman config file](https://github.com/containers/storage/blob/main/docs/containers-storage.conf.5.md) located at **`/home/demisto/.config/containers/storage.conf`**. If the Podman config file does not exist, you need to create it and change the ownership.

The new storage directory needs to be owned by the **demisto** user, otherwise, they will be denied access to it.

> **Warning:** Do not use NAS storage or a temporary (tmpfs) directory for the **`graphroot`** setting. The **`graphroot`** is where Podman keeps images, layers, and container state, so it must be on persistent local disk (not tmpfs, temporary, or network file systems). Otherwise, images and containers are lost on reboot or the storage driver fails.

> **Note:** We recommend reserving 150 GB for container storage, either in the /home partition or a different storage directory that you have set using the **`graphroot`** key.

1. If the Podman config file does not exist:
   1.  Create the Podman config file.

       **`sudo mkdir -p /home/demisto/.config/containers`**

       **`sudo cp /etc/containers/storage.conf /home/demisto/.config/containers`**
   2.  Change the ownership of the Podman config directory.

       **`sudo chown -R demisto:demisto /home/demisto/.config`**
2.  Create the new storage directory and make the **demisto** user its owner. Use the path you plan to set as the **`graphroot`**. For example:

    **`sudo mkdir -p /var/lib/containers/cortex-storage`**

    **`sudo chown -R demisto:demisto /var/lib/containers/cortex-storage`**
3.  To set a different directory for container storage, change the key: **`graphroot`** in the **`storage.conf`** file. For example:

    **`graphroot = "/var/lib/containers/cortex-storage"`**
4.  Some additional changes are required in the storage.conf file. Comment out the **`runroot`** setting by adding a **`#`** (hash) before it. For example:

    **`#runroot = "/run/containers/storage"`**

    > **Note:**
> Alternatively, the **runroot** setting may be set to some temporary directory that is accessible by the user demisto. If you choose to set the **runroot**, it must be a directory that is mounted as tmpfs (temporary filesystem), unlike the graphroot.

5.  Make sure the **`fuse-overlayfs`** package is installed on the host, because the **`mount_program`** setting requires it. On RHEL, install it by running:

    **`sudo dnf install -y fuse-overlayfs`**

    Then, under \[storage.options.overlay], uncomment the following line (remove the # from the start):

    **`mount_program = "/usr/bin/fuse-overlayfs"`**
6.  If the engine has already been installed, apply your changes to any existing containers:

    **`sudo -u demisto podman system migrate`**
7.  Verify the change (once the engine is installed):

    **`sudo -u demisto podman info | grep graph`**
