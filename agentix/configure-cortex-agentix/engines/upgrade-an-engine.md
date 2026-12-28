---
description: Upgrade Cortex AgentiX engines from the tenant or a remote machine.
tags:
  - cortex-agentix
---

# Upgrade an engine

Upgrade engines after a Cortex AgentiX major version change or a tenant-engine protocol version change. The **Status** column on the **Engines** page identifies engines that require an upgrade.

Your upgrade method depends on how you installed the engine:

* **Shell installer:** Upgrade the engine from the **Engines** page.
* **Other installation methods:** Remove the engine, then install it again.

### Upgrade an engine installed with the shell installer

The engine must be connected during the upgrade.

#### Configure upgrade variables

Before you upgrade, review the variables in the `upgrade.conf` file. Set any variables that your environment requires.

For a single engine, the file is `/usr/local/demisto/upgrade.conf`. For multiple engines, the file is `/usr/local/demisto/<engine-name>/upgrade.conf`.

You must configure this file when you use a web proxy server or a custom directory. Otherwise, the upgrade fails. You can set custom upgrade variables only for shell installations.

| Variable                               | Description                                                                                                                                                                                                                                                                                                                                                          | Default                                                         |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| https\_proxy                           | The URL of a web proxy server to use when connecting with the server. The variable name is case sensitive. Other common proxy variables, such as `http_proxy` or `HTTPS_PROXY` are ignored. Use `https_proxy` even if your proxy address begins with `http://`.                                                                                                      | Not set                                                         |
| SERVER\_URLS                           | The URL to connect to for hash validation. Set this variable if your tenant's address has changed. Use your tenant's API address, with the `api-` prefix added, instead of the UI address. For example: `SERVER_URLS="api-example.us.paloaltonetworks.com"`. Include only the IP/hostname and, optionally, a port. Do not include `https://` or any path at the end. | Public tenant URL                                               |
| TRUST\_ANY\_CERTIFICATE                | Determines whether the connection's SSL certificate must be trusted. This variable must be empty `""` to require certificate trust. When set to `-k`, trusts any certificate. We recommend enabling this setting. Verify first that the engine host has the required CA root certificate, especially if using a proxy.                                               | -k                                                              |
| XSOAR\_ENGINE\_AUTO\_UPGRADE\_TMP\_DIR | Specifies a directory to use for extracting upgrade files and executing the upgrade. For example, `XSOAR_ENGINE_AUTO_UPGRADE_TMP_DIR="/root/tmp/engine1"` For environments with multiple engines, each engine must use a different temporary directory. This variable must be set if you used the `--target` option in the shell installer.                          | By default, a random directory under the `/tmp` folder is used. |

#### Test upgrade connectivity

1.  Create a mock `d1_upgrade.sh` file to test upgrade connectivity.

    ```bash
    cd /usr/local/demisto
    echo test > d1_upgrade.sh
    ```

    The upgrade cron job removes this file within one minute.
2.  Check `/var/log/demisto/demisto_install.log` for connection errors.

    For multiple engines, check `/tmp/<engine name>/demisto_install.log`.
3. Verify that the log ends with a recent `Validation HTTPS request returned: false` message.
4. Update the `upgrade.conf` variables or network configuration if the log reports errors.

#### Upgrade the engine

1. On the **Engines** page, select the checkbox for the engine.
2. Select **Upgrade Engine**.

The upgrade can take several minutes. When it finishes, the version appears in the **Cortex AgentiX Version** column.

### Upgrade an engine installed by another method

If you did not use the shell installer, remove the engine and install it again.

1. On the **Engines** page, locate the engine that requires an update.
2. Select the relevant **Download files** link.
3. Remove the existing engine on the remote machine. For more information, see [Remove an engine](remove-an-engine).
4. Install the files you downloaded on the remote machine. For more information, see [Install an engine](install-an-engine).

The upgrade can take several minutes. When it finishes, the version appears in the **Cortex AgentiX Version** column.
