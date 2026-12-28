---
description: >-
  Install and configure a Cortex AgentiX engine for secure remote network
  connectivity.
tags:
  - cortex-agentix
---

# Install an engine

When you install the engine, the `d1.conf` is installed on the engine machine, which contains engine properties such as proxy, log level, and log files.

If Docker/Podman is already installed, the `python.engine.docker` and `powershell.engine.docker` keys are set to `true`.

If Docker or Podman is not available when the engine is installed, the key is set to `false`. If so, you need to set the key to `true` after installing Docker and Podman. Verify that `python.engine.docker` and `powershell.engine.docker` configuration keys are present in the `d1.conf` file.

{% hint style="info" %}
If you are using DEB, RPM, or Zip installation, install Docker or Podman.

Natively running Python or PowerShell integrations/scripts on Windows or Linux is not supported on Cortex AgentiX engines.
{% endhint %}

### Cortex AgentiX engine installation types

Cortex AgentiX supports the following file types for installation on the engine machine:

| Operating System | Details                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shell            | <p>For all Linux deployments, including Ubuntu and SUSE.<br>Automatically installs Docker/Podman, downloads Docker/Podman images, enables remote engine upgrade, and allows installation of multiple engines on the same machine.</p><p>The installation file is selected for you.<br>Shell installation supports the purge flag, which is false by default. To uninstall an engine, run the installer with the purge flag enabled.</p> |
| DEB              | For Ubuntu operating systems.                                                                                                                                                                                                                                                                                                                                                                                                           |
| RPM              | RHEL operating systems.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Zip              | Used for Amazon Linux 2 machines.                                                                                                                                                                                                                                                                                                                                                                                                       |
| Configuration    | Configuration file for download. When you install one of the other options, this `d1.conf` is installed on the engine machine.                                                                                                                                                                                                                                                                                                          |

{% hint style="info" %}
* When upgrading an engine installed using the Shell installation, use the **Upgrade Engine** feature on the **Engines** page.
* For Amazon Linux 2-type engines, upgrade these engine types using a zip-type engine and do not use the **Upgrade Engine** feature.
* For DEB/RPM engines, Python (including 3.x) and the containerization platform (Docker/Podman) must be installed and configured. For Docker or Podman to work correctly on an engine, [IPv4 forwarding](https://docs.docker.com/network/bridge/#enable-forwarding-from-docker-containers-to-the-outside-world) must be enabled.
{% endhint %}

### Install an engine

{% stepper %}
{% step %}
#### Create an engine

1. Select **Settings** → **Configurations** → **Engines** → **Create New Engine**.
2. In the **Engine Name** field, add a meaningful name for the engine.
3. Select an installer type.
4.  (Optional) (Shell only) Select the checkbox to enable multiple engines to run on the same machine.

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p>If you have an existing engine and you did not select the checkbox, and now you want to install another engine on the same machine, you need to delete the existing engine.</p></div>
5. (Optional) Add any required configuration in JSON format.
6. Click **OK** to create the engine.
{% endstep %}

{% step %}
#### Shell installation

For Linux systems, we recommend using the shell installer. If using Amazon Linux 2, use the zip installer.

1. Move the `.sh` file to the engine machine using a tool such as SSH or PuTTY.
2.  On the engine machine, grant execution permission by running the following command:

    `chmod +x /<engine-file-path>`
3.  Install the engine by typing one of the following commands:

    * With tools: `sudo <engine-file-path>`
    * Without tools: `sudo <engine-file-path> -- -tools=false`

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you receive a <code>permissions denied</code> error, it is likely that you do not have permission to access the <code>/tmp</code> directory.</p><p>If the installer fails to start due to a permissions issue, even if running as root, add one of the following two arguments when running the installer:</p><ul><li><code>--target &#x3C;path></code> - Extracts the installer files into the specified custom path.</li><li><code>--keep</code> - Extracts the installer files into the current working directory (without cleaning at the end).</li></ul><p>If using installer options such as <code>-- -tools=false</code>, the option should come after the <code>--target</code> or <code>--keep</code> arguments. For example:</p><p><code>sudo ./d1-installer.sh --target /some/temp/dir -- -tools=false</code></p><p>If you set a custom path when you run the installer, you must also set a custom path for upgrading your engine, or the upgrade will fail. For more information, see <a href="upgrade-an-engine">Upgrade an engine</a>.</p></div>
{% endstep %}

{% step %}
#### RPM/DEB installation

1. Move the file to the required machine using a tool such as SSH or PuTTY.
2. Type one of the following installation commands:
   * RHEL (RPM): `sudo rpm -Uvh d1-2.5_15418-1.x86_64.rpm`
   * Ubuntu (DEB): `sudo dpkg --install d1_xxx_amd64.deb`
3. Start the engine by running the following command: `sudo systemctl start d1`
{% endstep %}

{% step %}
#### Zip installation

For Zip installation on Amazon Linux 2, run the following commands:

1.  Create the engine folder.

    `mkdir /usr/local/demisto`
2.  Unzip the engine files to the folder created in the previous step.

    `unzip ./d1.zip -d /usr/local/demisto`
3.  Allow the process to bind to low-numbered ports.

    `setcap CAP_NET_BIND_SERVICE=+eip /usr/local/demisto/d1_linux_amd64`
4.  Change the owner of `/usr/local/demisto` to the demisto user.

    `chown -R demisto:demisto /usr/local/demisto`
5.  In `/etc/systemd/system` edit the `d1.service` file as follows (adjust the directory and the name of the binary file if needed).

    ```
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
6.  Run the following commands:

    `chown root:root /etc/systemd/system/d1.service`

    `chmod 644 /etc/systemd/system/d1.service`
7.  Run the engine process.

    **`systemctl start d1`**
8.  Verify that the engine is running.

    **`systemctl status d1`**
{% endstep %}

{% step %}
#### Verify that the engine is connected

1. Select **Settings** → **Configurations** → **Engines**.
2. Locate your engine on the **Engines** page and check that it is connected.
{% endstep %}

{% step %}
#### (Optional) Add the engine to a load-balancing group

When the engine is connected, you can add an engine to a load-balancing group by clicking **Load-Balancing Group** on the Engines page.

If you want to add the engine to a new group, click **Add to new group** from the list.

When the engine is in the load-balancing group, it cannot be used as an individual engine and does not appear when configuring an engine from the list.
{% endstep %}

{% step %}
#### (Optional) Set up a proxy

After installing the engine, you may want to set up a proxy, set up Docker hardening, or perform other related engine configurations. For more information, see [Configure Engines](configure-engines). You can also configure an integration instance to run on the engine you created.

<br>
{% endstep %}
{% endstepper %}
