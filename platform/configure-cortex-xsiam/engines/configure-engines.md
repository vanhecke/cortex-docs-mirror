# Configure engines
> Configure Cortex engines using the UI or the d1.conf configuration file.
Applies to: XSIAM AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines.md`
src: cortex-xsiam/configure-cortex-xsiam/engines/configure-engines, cortex-agentix/configure-cortex-agentix/engines/configure-engines

[only XSIAM]

When installing an engine, a `d1.conf` file is installed on your machine. Some configurations can only be done by editing the d1.conf file. If you install via Shell, you can edit the configuration in the UI as well as edit the file directly.

A use case for modifying the engine configuration is if you want to generate engine logs for a specific log level.

[/only]

[only AGENTIX]

When you install an engine, the installer creates a `d1.conf` file on the host. Some settings are available only in this file. If you install the engine with the Shell installer, you can also edit selected settings in Cortex AgentiX.

For example, set the log level to control the engine logs that it generates.

[/only]

### **Edit the `d1.conf` file**

[only XSIAM]

1.  On the machine on which you installed the engine, navigate to the `d1.conf` file:

| Installation Type | Location |
|---|---|
| RPM, DEB, Shell | `/usr/local/demisto`
If using multiple engines, the location is `/usr/local/demisto/`_`&#x3C;name of the engine>`_. For example, `/usr/local/demisto/d1_e1`
|
| ZIP | Same folder as the binary. |
2.  Modify the file as required. See Common properties when editing an engine configuration.

    You can also configure the engine to use a web proxy.

### **Modify the configuration in Cortex XSIAM**

[/only]

[only AGENTIX]

1.  On the engine host, open the directory that contains `d1.conf`.

| Installation Type | Location |
|---|---|
| RPM, DEB, Shell | `/usr/local/demisto`
If using multiple engines, the location is `/usr/local/demisto/`_`&#x3C;name of the engine>`_. For example, `/usr/local/demisto/d1_e1`
|
| ZIP | Same folder as the binary. |
2.  Modify `d1.conf` as required.\
    For more information, see Common properties when editing an engine configuration.

    You can also [configure the engine to use a web proxy](configure-engines/configure-the-engine-to-use-a-web-proxy.md).

### Modify configuration in Cortex AgentiX

[/only]

This option is available only for engines installed with the Shell installer. Enter configuration data in JSON format. The properties you specify override values in `d1.conf`.

1. In the Engines table, select the engine.
2. Select **Edit Configuration**.
3. In the **JSON formatted configuration** dialog box, modify the required properties. For more information, see Common properties when editing an engine configuration.

```json
{
  "LogLevel": "debug",
  "LogFile": "d1new.log"
}
```

### **Common properties when editing an engine configuration**

The following table describes common configuration properties. Edit them in `d1.conf`, which is in `/usr/local/demisto/` by default, or in the **JSON formatted configuration** dialog box when available.

| Property | Description | Edit |
|---|---|---|
| `http_proxy` `https_proxy`
| IP address of the proxy used by the engine. | `d1.conf` |
| `LogLevel` | Engine log level: `debug`, `info`, or `warning`. | `d1.conf` or the **JSON formatted configuration** dialog box |
| `log.rolling.maxfilesize` | Maximum log-file size in MB. The default is 20 MB. | `d1.conf` |
| `log.rolling.backups` | Maximum number of log files to retain. The default is 3. | `d1.conf` |
| `log.rolling.maxage` | Days to retain old log files. The default is 0. | `d1.conf` |
| `BindAddress` | Port used for agent connection requests and task responses. | `d1.conf` |
| `EngineURLs` | Tenant addresses that the engine tries to connect to. | `d1.conf` |
| `LogFile` | Path to the `d1.log` file. | `d1.conf` |
| `engine.handshake.max.retries.slow` | Reconnection time in minutes after communication is lost. The default is 600 (10 hours). | `d1.conf` |

For proxy configuration, see [Configure the engine to use a web proxy](configure-engines/configure-the-engine-to-use-a-web-proxy.md).

**Note:**
* For `log.rolling.maxage`, a day is 24 hours. It might not match a calendar day because of daylight saving time or leap seconds.
* If you change the `EngineURLs` tenant URL, update `SERVER_URLS` in `/usr/local/demisto/upgrade.conf` to support engine upgrades from the UI. Use only the host name, without `https://` or a path. For example, `SERVER_URLS="api-example.us.paloaltonetworks.com"`.
* If the engine cannot reconnect within `engine.handshake.max.retries.slow`, it disconnects. Restart the service.
