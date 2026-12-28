---
description: Learn how engines run integrations and automation tasks.
tags:
  - cortex-xdr
---

# What is an engine?

An engine is a proxy server application that is installed on a remote machine and enables communication between the remote machine and the Cortex XDR tenant. You can run playbooks, scripts, commands, and integrations on the remote machine, and the results are returned to the tenant.

While the Cortex XDR tenant includes a user interface that allows security analysts to create and manage playbooks, investigate issues, and perform other tasks, the engine operates behind the scenes to execute these playbooks and automate security actions. The separation between the user interface and the engine allows for the scalable and efficient execution of security automation and orchestration.

You can install multiple engines on the same machine (Shell installation only), which is useful in a dev-prod environment where you do not want to have numerous engines in different environments and to manage those machines.

{% hint style="info" %}
You cannot share a multiple-engine installation with a single-engine installation.
{% endhint %}

**Engine architecture**

![Engine architecture](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-0a8befb67b16d97986d470c19f0e31831a7c6084%2Fengine-architecture-cortex-xdr.png?alt=media)

Within the network, you need to allow the engine to access the Cortex XDR's IP address and listening port (by default, TCP 443). The engine always initiates the communication to Cortex XDR.

**Engine use cases**

An engine can be used for the following purposes:

*   **Engine proxy**

    Cortex XDR engines enable you to access internal or external services that are otherwise blocked by a firewall or a proxy. For example, if a firewall blocks external communication and you want to run the Rasterize integration, you need to install an engine to access the Internet.
*   **Engine load-balancing**

    Engines can be part of a load-balancing group, which enables the distribution of the command execution load. The load-balancing group uses an algorithm to efficiently share the workload for integrations that the group is assigned to, thereby speeding up execution time. In general, heavy workloads are caused by playbooks that run multiple commands.

    ![Engine load balancing](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-a6904f86d916d8e147e70ee51f7f0c016cf38276%2Fengine-load-balancing-cortex-xdr.png?alt=media)

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>When you add an engine to a load-balancing group, you cannot use that engine separately. The engine does not appear in the engines menu when configuring an integration instance, but you can choose the load-balancing group.</p></div>
