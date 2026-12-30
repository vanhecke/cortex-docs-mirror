# Configure the engine to use a web proxy

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Configure engines > Configure the engine to use a web proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-use-a-web-proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-use-a-web-proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-the-engine-to-use-a-web-proxy
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime

Proxy settings can be configured in an engine by adding them as an engine configuration.

> **Note:** You need to [configure Docker](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy) to use a proxy. When using a BlueCoat proxy, ensure you encode the values correctly.

1.  On the machine on which you installed the engine, navigate to the `d1.conf` file and add the following keys.

| Key | Value | Description |
| --- | --- | --- |
| `http_proxy` | `http://`For example, `http://user:password@proxy-server:3128` |  |
| Uses an HTTP proxy. Escape special characters. |  |  |
| `https_proxy` | `https://`For example, `https://user:password@proxy-server:3128` |  |
| Uses an HTTPS proxy. Escape special characters. |  |  |
| `no_proxy` | Comma-separated list of hostnames, domains, or IP addresses that bypass the proxy. Don't use a URL or credentials.For example, `localhost,127.0.0.1,.company.local` |  |
| Bypasses the proxy for the specified addresses. |  |  |
2.  If the environment variables are not set, or you wish to use different settings than those specified in the environment variables, set the configuration with your specific proxy details in the **`d1.conf`** file. For example:

    ```json
    {
      "http_proxy": "http://proxy.host.local:8080",
      "https_proxy": "https://proxy.host.local:8443",
      "no_proxy": "localhost,127.0.0.1,.company.local"
    }
    ```
3. Save the file.
4.  On the machine where you installed the engine, navigate to the `upgrade.conf` file and edit the file to set `https_proxy` to your proxy address. For example, `https_proxy="https://proxy.host.local:8443"`.

    > **Note:**
> In an environment with a single engine, go to `/usr/local/demisto/upgrade.conf`. In an environment with multiple engines, go to `/usr/local/demisto//upgrade.conf`, replacing  with the name of the engine.
> Note that the key is in the `upgrade.conf` file and must be `https_proxy`, even if your proxy address starts with `http://`.

5. Save the file.
