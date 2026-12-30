# Configure the engine to use a web proxy

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Engines > Configure engines > Configure the engine to use a web proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/configure-engines/configure-the-engine-to-use-a-web-proxy
Products: cortex-agentix
Summary: Configure a web proxy for Cortex AgentiX engine connectivity.
Configure proxy settings by adding them to the engine configuration.

> **Note:** You must [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When you use a BlueCoat proxy, encode the values correctly.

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
3.  Set the proxy values in `d1.conf` when the environment variables are not set. You can also use these values to override the environment variables.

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
