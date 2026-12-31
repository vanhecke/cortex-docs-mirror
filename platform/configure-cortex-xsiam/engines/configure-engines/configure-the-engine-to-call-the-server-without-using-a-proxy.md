# Configure the engine to call the server without using a proxy
> Configure a Cortex engine to connect directly without a proxy.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy, cortex-agentix/configure-cortex-agentix/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy

In some cases, due to specific environment architecture, you may need to configure the engine to use a proxy when working with integrations, but not use a proxy when calling the Cortex tenant.

1.  On the computer where you have installed the engine, go to the directory for `d1.conf` file.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

    For RPM, DEB, Shell go to `/usr/local/demisto`.
2. Add the following configuration:

[/only]

[only AGENTIX]

    For RPM, DEB, Shell, go to `/usr/local/demisto`.
2. Add the following configuration:

[/only]

[only XSIAM AGENTIX]

```json
{
  "engine.to.server.proxy": "false"
}
```

**Note:**
Default is `true`.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Key | Value |
|---|---|
| **`engine.to.server.proxy`** | **`false`** (default is **`true`**) |

[/only]
