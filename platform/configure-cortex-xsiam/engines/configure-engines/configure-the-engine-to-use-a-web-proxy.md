# Configure the engine to use a web proxy
> Configure a Cortex engine to connect through a web proxy.
Applies to: XSIAM AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-the-engine-to-use-a-web-proxy.md`
src: cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-the-engine-to-use-a-web-proxy, cortex-agentix/configure-cortex-agentix/engines/configure-engines/configure-the-engine-to-use-a-web-proxy

Configure proxy settings by adding them to the engine configuration.

[only XSIAM]

**Note:**
You need to [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When using a BlueCoat proxy, ensure you encode the values correctly.

[/only]

[only AGENTIX]

**Note:**
You must [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When you use a BlueCoat proxy, encode the values correctly.

[/only]

1. On the engine host, open the `d1.conf` file.
2.  Add the required proxy keys.

[only XSIAM]

| Key | Value | Description |
|---|---|---|
| `http_proxy` | `http://&#x3C;user:password@proxy-server:port>` For example, `http://user:password@proxy-server:3128`
| Uses an HTTP proxy. Escape special characters. |
| `https_proxy` | `https://&#x3C;user:password@proxy-server:port>` For example, `https://user:password@proxy-server:3128`
| Uses an HTTPS proxy. Escape special characters. |
| `no_proxy` | Comma-separated list of hostnames, domains, or IP addresses that bypass the proxy. Don't use a URL or credentials. For example, `localhost,127.0.0.1,.company.local`
| Bypasses the proxy for the specified addresses. |
3.  If the environment variables are not set, or you wish to use different settings than those specified in the environment variables, set the configuration with your specific proxy details in the **`d1.conf`** file. For example:

[/only]

[only AGENTIX]

| Key | Value | Description |
|---|---|---|
| `http_proxy` | `http://&#x3C;user:password@proxy-server:port>` For example, `http://user:password@proxy-server:3128`
| Uses an HTTP proxy. Escape special characters. |
| `https_proxy` | `https://&#x3C;user:password@proxy-server:port>` For example, `https://user:password@proxy-server:3128`
| Uses an HTTPS proxy. Escape special characters. |
| `no_proxy` | Comma-separated list of hostnames, domains, or IP addresses that bypass the proxy. Don't use a URL or credentials. For example, `localhost,127.0.0.1,.company.local`
| Bypasses the proxy for the specified addresses. |
3.  Set the proxy values in `d1.conf` when the environment variables are not set. You can also use these values to override the environment variables.

[/only]

    ```json
    {
      "http_proxy": "http://proxy.host.local:8080",
      "https_proxy": "https://proxy.host.local:8443",
      "no_proxy": "localhost,127.0.0.1,.company.local"
    }
    ```
4. Save `d1.conf`.
5.  Open the `upgrade.conf` file.

    For one engine, the file is `/usr/local/demisto/upgrade.conf`. For multiple engines, use `/usr/local/demisto/&#x3C;engine-name>/upgrade.conf`.
Use the `https_proxy` key, even when the proxy address starts with `http://`.

6. Set `https_proxy` to the proxy address. For example, `https_proxy="https://proxy.host.local:8443"`.
7. Save `upgrade.conf`.
