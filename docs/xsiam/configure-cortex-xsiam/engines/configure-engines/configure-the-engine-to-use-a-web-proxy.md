# Configure the engine to use a web proxy

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Configure engines > Configure the engine to use a web proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-the-engine-to-use-a-web-proxy
Products: cortex-xsiam
Summary: Configure a Cortex XSIAM engine to connect through a web proxy.
Configure proxy settings by adding them to the engine configuration.

> **Note:** You need to [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When using a BlueCoat proxy, ensure you encode the values correctly.

1. On the engine host, open the `d1.conf` file.
2.  Add the required proxy keys.

| Key | Value | Description |
| --- | --- | --- |
| `http_proxy` | `http://`For example, `http://user:password@proxy-server:3128` |  |
| Uses an HTTP proxy. Escape special characters. |  |  |
| `https_proxy` | `https://`For example, `https://user:password@proxy-server:3128` |  |
| Uses an HTTPS proxy. Escape special characters. |  |  |
| `no_proxy` | Comma-separated list of hostnames, domains, or IP addresses that bypass the proxy. Don't use a URL or credentials.For example, `localhost,127.0.0.1,.company.local` |  |
| Bypasses the proxy for the specified addresses. |  |  |
3.  If the environment variables are not set, or you wish to use different settings than those specified in the environment variables, set the configuration with your specific proxy details in the **`d1.conf`** file. For example:

    ```json
    {
      "http_proxy": "http://proxy.host.local:8080",
      "https_proxy": "https://proxy.host.local:8443",
      "no_proxy": "localhost,127.0.0.1,.company.local"
    }
    ```
4. Save `d1.conf`.
5.  Open the `upgrade.conf` file.

    > **Note:**
> For one engine, the file is `/usr/local/demisto/upgrade.conf`. For multiple engines, use `/usr/local/demisto//upgrade.conf`.
> Use the `https_proxy` key, even when the proxy address starts with `http://`.

6. Set `https_proxy` to the proxy address. For example, `https_proxy="https://proxy.host.local:8443"`.
7. Save `upgrade.conf`.
