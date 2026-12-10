---
description: Configure Cortex XSIAM engines using the UI or the d1.conf configuration file.
tags:
  - cortex-xsiam
---

# Configure engines

When installing an engine, a `d1.conf` file is installed on your machine. Some configurations can only be done by editing the d1.conf file. If you install via Shell, you can edit the configuration in the UI as well as edit the file directly.

A use case for modifying the engine configuration is if you want to generate engine logs for a specific log level.

### **Edit the `d1.conf` file**

1.  On the machine on which you installed the engine, navigate to the `d1.conf` file:

    | Installation Type | Location                                                                                                                                                                                                                    |
    | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | RPM, DEB, Shell   | <p><code>/usr/local/demisto</code></p><p>If using multiple engines, the location is <code>/usr/local/demisto/</code><em><code>&#x3C;name of the engine></code></em>. For example, <code>/usr/local/demisto/d1_e1</code></p> |
    | ZIP               | Same folder as the binary.                                                                                                                                                                                                  |
2.  Modify the file as required. See [Common properties when editing an engine configuration](configure-engines).

    You can also [configure the engine to use a web proxy](https://app.gitbook.com/s/TagezMGwqCDhCuxV7351/configure-cortex-xsoar/engines/configure-engines/configure-the-engine-to-use-a-web-proxy).

### **Modify the configuration in Cortex XSIAM**

This option is available only for engines installed with the Shell installer. Enter configuration data in JSON format. The properties you specify override values in `d1.conf`.

1. In the Engines table, select the engine.
2. Select **Edit Configuration**.
3. In the **JSON formatted configuration** dialog box, modify the required properties. For more information, see [Common properties when editing an engine configuration](configure-engines).

{% code overflow="wrap" %}
```json
{
  "LogLevel": "debug",
  "LogFile": "d1new.log"
}
```
{% endcode %}

### **Common properties when editing an engine configuration**

The following table describes common configuration properties. Edit them in `d1.conf`, which is in `/usr/local/demisto/` by default, or in the **JSON formatted configuration** dialog box when available.

| Property                                                   | Description                                                                              | Edit                                                         |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| <p><code>http_proxy</code><br><code>https_proxy</code></p> | IP address of the proxy used by the engine.                                              | `d1.conf`                                                    |
| `LogLevel`                                                 | Engine log level: `debug`, `info`, or `warning`.                                         | `d1.conf` or the **JSON formatted configuration** dialog box |
| `log.rolling.maxfilesize`                                  | Maximum log-file size in MB. The default is 20 MB.                                       | `d1.conf`                                                    |
| `log.rolling.backups`                                      | Maximum number of log files to retain. The default is 3.                                 | `d1.conf`                                                    |
| `log.rolling.maxage`                                       | Days to retain old log files. The default is 0.                                          | `d1.conf`                                                    |
| `BindAddress`                                              | Port used for agent connection requests and task responses.                              | `d1.conf`                                                    |
| `EngineURLs`                                               | Tenant addresses that the engine tries to connect to.                                    | `d1.conf`                                                    |
| `LogFile`                                                  | Path to the `d1.log` file.                                                               | `d1.conf`                                                    |
| `engine.handshake.max.retries.slow`                        | Reconnection time in minutes after communication is lost. The default is 600 (10 hours). | `d1.conf`                                                    |

For proxy configuration, see [Configure the engine to use a web proxy](configure-engines/configure-the-engine-to-use-a-web-proxy).

{% hint style="info" %}
* For `log.rolling.maxage`, a day is 24 hours. It might not match a calendar day because of daylight saving time or leap seconds.
* If you change the `EngineURLs` tenant URL, update `SERVER_URLS` in `/usr/local/demisto/upgrade.conf` to support engine upgrades from the UI. Use only the host name, without `https://` or a path. For example, `SERVER_URLS="api-example.us.paloaltonetworks.com"`.
* If the engine cannot reconnect within `engine.handshake.max.retries.slow`, it disconnects. Restart the service.
{% endhint %}
