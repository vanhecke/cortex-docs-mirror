---
description: Configure a Cortex XSIAM engine to connect through a web proxy.
tags:
  - cortex-xsiam
---

# Configure the engine to use a web proxy

Configure proxy settings by adding them to the engine configuration.

{% hint style="info" %}
You need to [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When using a BlueCoat proxy, ensure you encode the values correctly.
{% endhint %}

1. On the engine host, open the `d1.conf` file.
2.  Add the required proxy keys.

    | Key           | Value                                                                                                                                      | Description                                                                                 |
    | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
    | `http_proxy`  | <p><code>http://``&#x3C;user:password@proxy-server:port#></code></p><p>For example <code>http://user:password@proxy-server:3128</code></p> | Environment uses HTTP proxy. Special characters must be escaped.                            |
    | `https_proxy` | <p><code>https://``user:password@proxy-server:port#</code></p><p>For example, <code>https://user:password@proxy-server:3128</code></p>     | Environment uses HTTPS proxy. Special characters must be escaped.                           |
    | `no_proxy`    | <p><code>http://``&#x3C;user:password@proxy-server:port#></code></p><p>For example <code>http://user:password@proxy-server:3128</code></p> | For specific addresses, a proxy bypass will be applied. Special characters must be escaped. |
3.  If the environment variables are not set, or you wish to use different settings than those specified in the environment variables, set the configuration with your specific proxy details in the **`d1.conf`** file. For example:

    ```json
    {
      "http_proxy": "http://proxy.host.local:8080",
      "https_proxy": "https://proxy.host.local:8443"
      "no_proxy": "https://proxy.host.local:8020"
    }
    ```
4. Save `d1.conf`.
5.  Open the `upgrade.conf` file.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>For one engine, the file is <code>/usr/local/demisto/upgrade.conf</code>. For multiple engines, use <code>/usr/local/demisto/&#x3C;engine-name>/upgrade.conf</code>.</p><p>Use the <code>https_proxy</code> key, even when the proxy address starts with <code>http://</code>.</p></div>
6. Set `https_proxy` to the proxy address. For example, `https_proxy="https://proxy.host.local:8443"`.
7. Save `upgrade.conf`.
