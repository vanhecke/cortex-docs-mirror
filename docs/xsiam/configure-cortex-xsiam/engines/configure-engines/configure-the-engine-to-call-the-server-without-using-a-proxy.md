# Configure the engine to call the server without using a proxy

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Configure engines > Configure the engine to call the server without using a proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy
Products: cortex-xsiam
Summary: Configure a Cortex XSIAM engine to connect directly without a proxy.
In some cases, due to specific environment architecture, you may need to configure the engine to use a proxy when working with integrations, but not use a proxy when calling the Cortex XSIAM tenant.

1.  On the computer where you have installed the engine, go to the directory for `d1.conf` file.

    For RPM, DEB, Shell go to `/usr/local/demisto`.
2. Add the following configuration:

```json
{
  "engine.to.server.proxy": "false"
}
```

> **Note:** Default is `true`.
