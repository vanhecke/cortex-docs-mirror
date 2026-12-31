# Troubleshoot Docker Issues
> Troubleshoot Docker installation, container, and runtime issues on Cortex engines.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/troubleshoot-docker-issues, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/troubleshoot-docker-issues, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/troubleshoot-docker-issues, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/troubleshoot-docker-issues, cortex-agentix/configure-cortex-agentix/engines/docker/troubleshoot-docker-issues

The following provides troubleshooting solutions for Docker networking and performance issues.

### **Troubleshoot Docker networking issues**

[only XSIAM AGENTIX]

In Cortex, integrations and scripts run either on the tenant or on an engine.

[/only]

[only XSIAM]

If you have Docker networking issues when using an engine, modify the `d1.conf` file.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

In Cortex, integrations and scripts run either on the tenant, or on an engine.

If you have Docker networking issues when using an engine, you need to modify the d1.conf file.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

1. On the machine where the Engine is installed, open the `d1.conf` file.
2.  Add the following to the `d1.conf` file:

[/only]

[only AGENTIX]

If you have Docker networking issues when using an engine, modify the d1.conf file.

1. On the machine where the Engine is installed, open the **`d1.conf`** file.
2.  Add the following to the ~~`d1.conf`~~ file:

[/only]

[only XSIAM AGENTIX]

    ```json
    {
    	"LogLevel": "info",
    	"LogFile": "/var/log/demisto/d1.log",
    	"EngineURLs": [
    	"wss://1234.demisto.live/d1ws"
    	],
    	"BindAddress": ":443",
    	"EngineID": "XYZ",
    	"ServerPublic": "ABC",
    	"ArtifactsFolder": "",
    	"TempFolder": "",
    	"python.pass.extra.keys": "--network=host"
    	}
    ```
3. Save the file.
4. Restart the engine using `sudo systemctl restart d1`.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    ```
    {
    	"LogLevel": "info",
    	"LogFile": "/var/log/demisto/d1.log",
    	"EngineURLs": [
    	"wss://1234.demisto.live/d1ws"
    	],
    	"BindAddress": ":443",
    	"EngineID": "XYZ",
    	"ServerPublic": "ABC",
    	"ArtifactsFolder": "",
    	"TempFolder": "",
    	"python.pass.extra.keys": "--network=host"
    	}
    ```
3. Save the file.
4. Restart the engine using **`sudo systemctl restart d1`**.

[/only]

### Troubleshoot Docker performance issues

This information is intended to help resolve the following Docker performance issues.

[only XSIAM AGENTIX]

* Containers are getting stuck.
* The Docker process consumes many resources.
* Time synchronization issues between the container and the operating system.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Containers are getting stuck.
* The Docker process consumes a lot of resources.
* Time synchronization issues between the container and the operating system.

[/only]

**Cause**

The installed Docker package and its dependencies are not up to date.

**Workaround**

1.  Update the package manager cache.

| Linux Distribution | Command |
|---|---|
| Debian | `apt-get update` |
2.  (Optional) Check for a newer version of the Docker package.

| Linux Distribution | Command |
|---|---|
| Debian | `apt-cache policy docker` |
3.  Update the Docker package.

| Linux Distribution | Command |
|---|---|
| Debian | `apt-get update docker` |
