# Configure the engine to call the server without using a proxy

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Engines > Configure engines > Configure the engine to call the server without using a proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy
Products: cortex-agentix
Summary: Configure a Cortex AgentiX engine to connect to the server without a proxy.
In some cases, due to specific environment architecture, you may need to configure the engine to use a proxy when working with integrations, but not use a proxy when calling the Cortex AgentiX tenant.

1.  On the computer where you have installed the engine, go to the directory for `d1.conf` file.

    For RPM, DEB, Shell, go to `/usr/local/demisto`.
2. Add the following configuration:

```json
{
  "engine.to.server.proxy": "false"
}
```

> **Note:** Default is `true`.
