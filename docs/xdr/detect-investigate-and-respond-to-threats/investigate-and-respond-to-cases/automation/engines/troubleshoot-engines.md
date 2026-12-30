# Troubleshoot engines

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Automation > Engines > Troubleshoot engines
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/troubleshoot-engines
Products: cortex-xdr
Summary: Troubleshoot engines by accessing logs and viewing errors.
When troubleshooting engines, access the logs from **Settings → Configurations → Engines** and select the engine from which you want to download the logs.

> **Note:** Ensure that pop-ups are not blocked by your browser.

**Debug engines**

The **d1.log** file is created whenever an engine is running. The **d1.log** file contains information necessary for your customer success team to debug any engine-related issue. The file records any errors and whether the engine is connected.

[image: engine-debug.png]

**Troubleshoot engine installation**

&gt; **Note:** If the installer fails to start due to a permissions issue, even if running as root, add one of the following two arguments when running the installer:
&gt;
&gt; **Note:** * `--target <path>` - Extracts the installer files into the specified custom path.
&gt; * `--keep` - Extracts the installer files into the current working directory (without cleaning at the end).
&gt;
&gt; **Note:** If using installer options such as `-- -tools=false`, the option should come after the `--target` or `--keep` arguments. For example:
&gt;
&gt; **Note:** `sudo ./d1-installer.sh --target /some/temp/dir -- -tools=false`
&gt;
&gt; **Note:** If you set a custom path when you run the installer, you must also set a custom path for upgrading your engine or the upgrade will fail. For more information, see [Upgrade an engine](upgrade-an-engine.md).

After installing the engine, check that the engine is connected to the Cortex XDR tenant and that it is running.

1. Go to **Settings** → **Configurations** → **Data Broker** → **Engines** and verify that the engine is connected.
2.  If the engine is not connected, run the following command on the engine server to check if the engine service is running.

    **`sudo systemctl status d1`**

    &gt; **Note:**
&gt; If the **Allow running multiple engines on the same machine** option is selected, run the command:
&gt; **sudo systemctl status d1_**

3.  Access the d1 log on the engine server.

    **`sudo tail -f /var/log/demisto/d1.log`**

    * If the engine service is not running, and there’s nothing relevant in the log, run **`journalctl`** on the engine server to understand why the installation failed.
    *   If the engine service is running, review the errors to see if the engine is failing to connect or if there are other issues. Ignore errors that mention `d2ws`; they aren't related to the engine's connection to the tenant, which uses `d1ws`. Most often, the server address is incorrect and you will see an error like this:

        `error Cannot connect to [wss://<mainserverip hostname="">/d1ws]: wss://<mainserverip hostname="">/d1ws: dial tcp: lookup localhost: no such host. . Waiting 3 seconds. Will try until…`

        In this case, navigate to `/usr/local/demisto/d1.conf` and change the **`EngineURLs`** parameter to an address the engine can reach. Check the addresses at the beginning of the _upgrade_engine.sh_ file. If the addresses are not correct, set the correct addresses in the `/usr/local/demisto/upgrade.conf` file, as a comma-separated list.

        The configurations that might affect the `upgrade_engine.sh` script are the following variables are located at the beginning of the script:

        * **`SERVER_URLS`**
        * **`TRUST_ANY_CERT`**

        If you make a change to the baseURLs configuration, you must apply the change in `/usr/local/demisto/d1.conf` AND in `/usr/local/demisto/upgrade.conf` under the SERVER_URLS var. For SERVER_URLS, specify only the IP/hostname and, optionally, a port. Do not include `https://` or any path at the end.

        If you make a change in the `engine.connection.trust_any_certificate` configuration, you must apply the change in `/usr/local/demisto/upgrade.conf` as follows:

        * If the `engine.connection.trust_any_certificate` configuration was set to true (trust any certificate), set the TRUST_ANY_CERT variable to -k.
        * If the `engine.connection.trust_any_certificate` configuration was set to false, the TRUST_ANY_CERT variable should be blank (““).

        &gt; **Note:**
&gt; Any changes made to variables in the `upgrade_engine.sh` file are reset after each upgrade. We recommend instead using the `upgrade.conf` file to set variables.

    &gt; **Note:**
&gt; You can ignore the following error: **Cannot create folder '/var/lib/demisto'**

4. To check the connectivity from the engine to the Cortex XDR tenant, see _Troubleshoot engine connectivity_ below.
5. If the installation issue remains, open a support case with logs from the engine.
   1. On the engine server, in `/usr/local/demisto/d1.conf`, set "LogLevel": "debug”.
   2.  Restart the d1 service and let it run for a few minutes.

       **`sudo systemctl restart d1`**

       &gt; **Note:**
&gt; If the **Allow running multiple engines on the same machine** option is selected, run the command:
&gt; **sudo systemctl status d1_**

   3.  Capture a\*\* `journalctl`\*\*:

       **`journalctl --since "1 day ago" &gt; engineTroubleshootingJournalctl.log`**
   4.  On the engine server, tar up the log, conf, **`journalctl`**, and install log on the engine.

       **`tar -cvzf engineLogs.tar.gz /var/log/demisto /usr/local/demisto/d1.conf /tmp/demisto_install.log engineTroubleshootingJournalctl.log`**

</mainserverip></mainserverip></path>

**Troubleshoot engine upgrades**

During an upgrade, the upgrade file is sent to the engine server. A cron job running on the engine server checks if that file exists. The most common upgrade error is that the job is not running, so the new installer does not run.

&gt; **Note:** If the installer fails to start due to a permissions issue, even if running as root, add one of the following two arguments when running the installer:
&gt;
&gt; **Note:** * `--target <path>` - Extracts the installer files into the specified custom path.
&gt; * `--keep` - Extracts the installer files into the current working directory (without cleaning at the end).
&gt;
&gt; **Note:** If using installer options such as `-- -tools=false`, the option should come after the `--target` or `--keep` arguments. For example:
&gt;
&gt; **Note:** `sudo ./d1-installer.sh --target /some/temp/dir -- -tools=false`

1. SSH to the machine.
2.  Check the d1 service status on the engine server. It is possible that it stopped or doesn't exist.

    **`sudo systemctl status d1`**

    &gt; **Note:**
&gt; If the **Allow running multiple engines on the same machine** option is selected, run the command:
&gt; **sudo systemctl status d1_**

3.  Access the installer log on the engine server and review the error.

    **`sudo vi /tmp/demisto_install.log`**
4. Rerun the installer on the engine using one of the following options. You can open a second window and run **`watch df -h`**. If the problem seems to be disk space, you should resolve the disk space issue and then rerun the installer.
5. Do one of the following:
   *   Download the installer from the user interface and copy it to the engine.

       Add the following commands:

       `sudo chmod +x installer.sh`

       `sudo ./installer.sh -- -y`
   * Verify that `/usr/local/demisto/d1_upgrade.sh` exists.
     1.  Run the following commands:

         `sudo chmod +x /usr/local/demisto/d1_upgrade.sh`

         `sudo /usr/local/demisto/d1_upgrade.sh`
     2. If `d1_upgrade.sh` doesn't exist, check if `/usr/local/demisto/archived_d1_upgrade.sh` exists and that it was created at the time of the attempted upgrade.
     3.  If the file exists and was created at the time of the attempted upgrade, run the following commands on the engine server:

         `sudo chmod +x /usr/local/demisto/archived_d1_upgrade.sh`

         `sudo /usr/local/demisto/archived_d1_upgrade.sh`

</path>

**Troubleshoot engine connectivity**

The following provides instructions for troubleshooting connectivity issues from the engine to the endpoint.

1. Follow the instructions in [network troubleshooting](https://xsoar.pan.dev/docs/reference/articles/troubleshooting-guide#host-based-networking).
2.  Ensure that the engine can reach the endpoint by running the following command on the engine server.

    **`sudo curl -kvv <endpointurl>`**
3.  If the engine could not reach the endpoint, try the IP with curl instruction adding the http(s)//, or try using ping.

    If this works, add the IP to the /etc/hosts file with the hostname and try to reach the endpoint again by running the following command on the engine server

    **`sudo curl -kvv <endpointurl>`**

    If this still fails, then this is an issue of connectivity between the engine and endpoint and you need to resolve this with your networking team.
4. After connectivity has been confirmed via curl:
   *   Try connecting within Docker without passing host networking.

       **`docker run -it --rm demisto/netutils:1.0.0.6138 curl -kvv <endpointurl>`**

       If this succeeds but the integration still fails, it could be an integration credentials issue. In that case, open a [support case](https://support.paloaltonetworks.com/support).
   *   If, without passing the host networking fails, run the following:

       **`docker run -it --rm --network=host demisto/netutils:1.0.0.6138 curl -kvv <endpointurl>`**

       If this succeeds, add \*\*`"python.pass.extra.keys": "--network=host" to /usr/local/demisto/d1.conf` \*\*and retest the integration.

       If you see a Docker or SELinux issue, see [Troubleshoot Docker networking issues](install-an-engine/docker/troubleshoot-docker-issues.md).
5. If the installation issue remains, open a support case with logs from the engine.
   1. On the engine server, in `/usr/local/demisto/d1.conf`, set "LogLevel": "debug”.
   2.  Restart the d1 service and let it run for a few minutes.

       **`sudo systemctl restart d1`**

       &gt; **Note:**
&gt; If the **Allow running multiple engines on the same machine** option is selected, run the command:
&gt; **sudo systemctl status d1_**

   3.  Capture a journalctl:

       **`journalctl --since "1 day ago" &gt; engineTroubleshootingJournalctl.log`**
   4.  On the engine server, tar up the logs, conf, journalctl, and install log on the engine.

       **`tar -cvzf engineLogs.tar.gz /var/log/demisto /usr/local/demisto/d1.conf /tmp/demisto_install.log engineTroubleshootingJournalctl.log`**

</endpointurl></endpointurl></endpointurl></endpointurl>

**Engine 443 error**

This error might occur when a connection is established between an engine and the Cortex XDR tenant, because, by default, Linux does not allow processes to listen on low-level ports.

**Error Message**

**`listen tcp :443: bind: permission denied`**

**Solution**

* In the `d1.conf` file, change the port number to a higher one, for example, 8443.
* Run this command: **`sudo setcap CAP_NET_BIND_SERVICE=+eip /path/to/binary`**. After running this command the server should be able to bind to low-numbered ports.

**Bad handshake error**

This error can occur in the engine logs relating to a bad handshake on the engine trying to connect to a Cortex XDR tenant.

**Error Message**

**`Cannot connect to [wss:/xxx]: [wss://xxx|wss://xxx/]: websocket: bad handshake`**

**Solution**

Verify that time is synchronized on the engine to a reliable NTP source. When timing is off on the engine, this can cause a failure during the SSL/TLS handshake process. When time is resynced, connectivity from the engine to the parent server should be restored.
