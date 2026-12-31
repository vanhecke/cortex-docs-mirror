# What is an engine?
> Learn what a Cortex engine is and how it securely runs integrations and automation.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/what-is-an-engine, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/what-is-an-engine, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/what-is-an-engine, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/what-is-an-engine, cortex-agentix/configure-cortex-agentix/engines/what-is-an-engine

An engine is a proxy server application that is installed on a remote machine and enables communication between the remote machine and the Cortex tenant. You can run playbooks, scripts, commands, and integrations on the remote machine, and the results are returned to the tenant.

While the Cortex tenant includes a user interface that allows security analysts to create and manage playbooks, investigate issues, and perform other tasks, the engine operates behind the scenes to execute these playbooks and automate security actions. The separation between the user interface and the engine allows for the scalable and efficient execution of security automation and orchestration.

You can install multiple engines on the same machine (Shell installation only), which is useful in a dev-prod environment where you do not want to have numerous engines in different environments and to manage those machines.

[only XSIAM AGENTIX]

**Note:**
You cannot share a multi-engine installation with a single-engine installation.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

**Note:**
You cannot share a multiple-engine installation with a single-engine installation.

[/only]

### **Engine architecture**

[only XSIAM]

Within the network, you need to allow the engine to access the Cortex XSIAM’s IP address and listening port (by default, TCP 443). The engine always initiates the communication to Cortex XSIAM.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Engine architecture

Within the network, you need to allow the engine to access the Cortex's IP address and listening port (by default, TCP 443). The engine always initiates the communication to Cortex.

[/only]

[only AGENTIX]

Within the network, allow the engine to access the Cortex AgentiX’s IP address and listening port (by default, TCP 443). The engine always initiates the communication to Cortex AgentiX.

[/only]

### **Engine use cases**

An engine can be used for the following purposes:

*   **Engine proxy**

    Cortex engines enable you to access internal or external services that are otherwise blocked by a firewall or a proxy. For example, if a firewall blocks external communication and you want to run the Rasterize integration, you need to install an engine to access the Internet.
*   **Engine load-balancing**

    Engines can be part of a load-balancing group, which enables the distribution of the command execution load. The load-balancing group uses an algorithm to efficiently share the workload for integrations that the group is assigned to, thereby speeding up execution time. In general, heavy workloads are caused by playbooks that run multiple commands.

[only XDR CLOUD-PM CLOUD-RT]

    Engine load balancing

[/only]

    When you add an engine to a load-balancing group, you cannot use that engine separately. The engine does not appear in the engines menu when configuring an integration instance, but you can choose the load-balancing group.
