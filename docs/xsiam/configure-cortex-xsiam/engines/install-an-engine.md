# Install an engine

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Install an engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine
Products: cortex-xsiam
Summary: Install and configure a Cortex XSIAM engine for integration and automation workloads.
When you install the engine, the `d1.conf` is installed on the engine machine, which contains engine properties such as proxy, log level, and log files.

If Docker/Podman is already installed, the `python.engine.docker` and `powershell.engine.docker` keys are set to `true`.

If Docker or Podman is not available when the engine is installed, the key is set to `false`. If so, you need to set the key to `true` after installing Docker and Podman. Verify that `python.engine.docker` and **`powershell.engine.docker`** configuration keys are present in the **`d1.conf`** file.

> **Note:** If you are using DEB, RPM, or ZIP installation, install Docker or Podman.
>
> **Note:** Natively running Python or PowerShell integrations/scripts on Windows or Linux is not supported on Cortex XSIAM engines.

### Cortex XSIAM engine installation types

Cortex XSIAM supports the following file types for installation on the engine machine:

| Operating system | Details |
| --- | --- |
| Shell | For all Linux deployments, including Ubuntu and SUSE. |
Automatically installs Docker/Podman, downloads Docker/Podman images, enables remote engine upgrades, and allows installation of multiple engines on the same machine.
The installation file is selected for you. Shell installation supports the purge flag, which is false by default. To uninstall an engine, run the installer with the purge flag enabled.
 |
| DEB              | For Ubuntu operating systems.                                                                                                                                                                                                                                                                                                                                                                                                            |
| RPM              | For RHEL operating systems.                                                                                                                                                                                                                                                                                                                                                                                                              |
| ZIP              | Used for Amazon Linux 2 machines.                                                                                                                                                                                                                                                                                                                                                                                                        |
| Configuration    | Configuration file for download. When you install one of the other options, this `d1.conf` file is installed on the engine machine.                                                                                                                                                                                                                                                                                                      |

> **Note:** * When upgrading an engine installed using the Shell installation, use **Upgrade Engine** on the **Engines** page.
> * For Amazon Linux 2 engines, use a zip-type engine and do not use **Upgrade Engine**.
> **Note:** * For DEB and RPM installations, manually install install-docker or install-podman and all dependencies.
> * For DEB/RPM engines, Python (including 3.x) and the containerization platform (Docker/Podman) must be installed and configured. For Docker or Podman to work correctly on an engine, [IPv4 forwarding](https://docs.docker.com/network/bridge/#enable-forwarding-from-docker-containers-to-the-outside-world) must be enabled.

### Install an engine

### Create an engine

1. Select **Settings** → **Configurations** → **Data Broker** → **Engines** → **Create New Engine**.
2. In the **Engine Name** field, add a meaningful name for the engine.
3. Select an installer type.
4.  (Optional) (Shell only) Select the checkbox to enable multiple engines on the same machine.

    > **Warning:**
> If you have an existing engine and you did not select the checkbox, and now you want to install another engine on the same machine, you need to delete the existing engine.

5. (Optional) Add any required configuration in JSON format.
6. Click **OK** to create the engine.

### Shell installation

For Linux systems, use the Shell installer. For Amazon Linux 2, use the ZIP installer.

1. Move the `.sh` file to the engine machine using a tool such as SSH or PuTTY.
2. On the engine machine, grant execution permission by running the following command:\
   `chmod +x /<engine-file-path>`
3. Install the engine by typing one of the following commands:
   * With tools: `sudo <engine-file-path>`
   * Without tools: `sudo <engine-file-path> -- -tools=false`

> **Note:** If you receive a `permissions denied` error, it is likely that you do not have permission to access the **`/tmp`** directory.
>
> **Note:** If the installer fails to start due to a permissions issue, even if running as root, add one of the following two arguments when running the installer:
>
> **Note:** * `--target <path>` - Extracts the installer files into the specified custom path.
> * `--keep` - Extracts the installer files into the current working directory (without cleaning at the end).
>
> **Note:** If using installer options such as `-- -tools=false`, the option should come after the `--target` or `--keep` arguments. For example:
>
> **Note:** `sudo ./d1-installer.sh --target /some/temp/dir -- -tools=false`
>
> **Note:** If you set a custom path when you run the installer, you must also set a custom path for upgrading your engine, or the upgrade will fail. For more information, see [Upgrade an engine](upgrade-an-engine.md).

### RPM/DEB installation

1. Move the file to the required machine using a tool such as SSH or PuTTY.
2. Type one of the following installation commands:
   * RHEL (RPM): `sudo rpm -Uvh d1-2.5_15418-1.x86_64.rpm`
   * Ubuntu (DEB): `sudo dpkg --install d1_xxx_amd64.deb`
3. Start the engine by running the following command: `sudo systemctl start d1`

### ZIP installation

For ZIP installation on Amazon Linux 2, run the following commands:

1. Create the engine folder.\
   `mkdir /usr/local/demisto`
2. Unzip the engine files to the folder created in the previous step.\
   `unzip ./d1.zip -d /usr/local/demisto`
3. Allow the process to bind to low-numbered ports.\
   `setcap CAP_NET_BIND_SERVICE=+eip /usr/local/demisto/d1_linux_amd64`
4. Change the owner of `/usr/local/demisto` to the demisto user.\
   `chown -R demisto:demisto /usr/local/demisto`
5. In `/etc/systemd/system` edit the `d1.service` file as follows (adjust the directory and the name of the binary file if needed).

```programlisting
 [Unit]
Description=Demisto Engine Service
After=network.target
[Service]
Type=simple
User=demisto
WorkingDirectory=/usr/local/demisto
ExecStart=/usr/local/demisto/d1_linux_amd64
EnvironmentFile=/etc/environment
Restart=always
[Install]
WantedBy=multi-user.target
```

6. Run the following commands:\
   `chown root:root /etc/systemd/system/d1.service`\
   `chmod 644 /etc/systemd/system/d1.service`
7. Run the engine process.\
   `systemctl start d1`
8. Verify that the engine is running.\
   `systemctl status d1`

### Verify that the engine is connected

1. Select **Settings** → **Configurations** → **Data Broker** → **Engines**.
2. Locate your engine on the **Engines** page and verify that it is connected.

### (Optional) Add the engine to a load-balancing group

When the engine is connected, you can add an engine to a load-balancing group by clicking **Load-Balancing Group** on the Engines page.

If you want to add the engine to a new group, click **Add to new group** from the list.

When the engine is in the load-balancing group, it cannot be used as an individual engine and does not appear when configuring an engine from the list.

### (Optional) Set up a proxy

After installing the engine, you may want to set up a proxy, set up Docker hardening, or perform other related engine configurations. For more information, see configure-engines. You can also configure an integration instance to run on the engine you created.
