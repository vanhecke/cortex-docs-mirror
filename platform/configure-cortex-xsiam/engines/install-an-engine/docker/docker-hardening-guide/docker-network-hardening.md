# Docker network hardening
> Configure Docker network hardening for secure Cortex engine communication.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/docker-hardening-guide/docker-network-hardening, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-hardening-guide/docker-network-hardening, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/docker-network-hardening, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/docker-network-hardening, cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide/docker-network-hardening

[only XSIAM XDR CLOUD-PM CLOUD-RT]

Docker creates its networking stack that enables containers to communicate with other networking endpoints. You can use iptables rules to restrict which networking sources the containers communicate with. By default, Docker uses a networking configuration that allows unrestricted communication for containers, so that containers can communicate with all IP addresses.

[/only]

[only AGENTIX]

Docker creates its own networking stack that enables containers to communicate with other network endpoints. You can use iptables rules to restrict which networking sources the containers communicate with. By default, Docker uses a networking configuration that allows unrestricted communication for containers, so that containers can communicate with all IP addresses.

[/only]

[only XSIAM AGENTIX]

### Block network access to the host machine

[/only]

[only XDR CLOUD-PM CLOUD-RT]

*   **Block network access to the host machine**

[/only]

Integrations and scripts running within containers do not usually require access to the host network. For added security, you can block network access from containers to services running on the engine machine.

[only XSIAM AGENTIX]

For example, to limit all source IPs from containers that use the IP ranges 172.16.0.0/12, run `sudo iptables -I INPUT -s 172.16.0.0/12 -d 10.18.18.246 -j DROP`. This also ensures that new Docker networks that use addresses in the IP address range of 172.16.0.0/12 are blocked from accessing the host's private IP. The default IP range used by Docker is 172.16.0.0/12. If you configured a different range in Docker's **`daemon.json`** config file, use the configured range. Alternatively, you can limit specific interfaces by using the interface name, such as `docker0`, as a source.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    For example, to limit all source IPs from containers that use the IP ranges 172.16.0.0/12, run **`sudo iptables -I INPUT -s 172.16.0.0/12 -d 10.18.18.246 -j DROP`**. This also ensures that new Docker networks that use addresses in the IP address range of 172.16.0.0/12 are blocked from access to the host private IP. The default IP range used by Docker is 172.16.0.0/12. If you configured a different range in Docker's **`daemon.json`** config file, use the configured range. Alternatively, you can limit specific interfaces by using the interface name, such as **`docker0`**, as a source.

[/only]

1.  Add the following iptables rule for each private IP on the tenant machine:

[only XSIAM AGENTIX]

    `sudo iptables -I INPUT -s <`_`IP address range`_`> -d <`_`host private ip address`_`> -j DROP`
2. (Optional) To view a list of all private IP addresses on the host machine, run `sudo ifconfig -a`

### **Assign a Docker network for a Docker image**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

        **`sudo iptables -I INPUT -s <`**_**`IP address range`**_**`> -d <`**_**`host private ip address`**_**`> -j DROP`**
    2. (Optional) To view a list of all private IP addresses on the host machine, run **`sudo ifconfig -a`**
*   **Assign a Docker network for a Docker image**

[/only]

If your engine is installed on a cloud provider such as AWS or GCP, it is best practice to block containers from accessing the cloud provider’s instance metadata service. The metadata service is accessed via IP address **`169.254.169.254`**. For more information about the metadata service and the data exposed, see the AWS and GCP documentation

There are cases where you might need to provide access to the metadata service. For example, access is required when using an AWS integration that authenticates via the available role from the instance metadata service. You can create a separate Docker network, without the blocked iptable rule, to be used by the AWS integration’s Docker container. For most AWS integrations, the relevant Docker image is: **`demisto/boto3py3`**

1.  Create a new Docker network by running the following command:

[only XSIAM]

    `sudo docker network create -d bridge -o com.docker.network.bridge.name=docker-metadata aws-metadata`
2. Edit the engine configuration file either by editing the `d1.conf` file, or if you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../configure-engines.md).
3.  Add the following key.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

        **`sudo docker network create -d bridge -o com.docker.network.bridge.name=docker-metadata aws-metadata`**
    2. Edit the engine configuration file either by editing the `d1.conf` file, or If you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines.md).
    3.  Add the following key.

[/only]

    `"python.pass.extra.keys.demisto/boto3py3": "--network=aws-metadata"`
4. Save the changes.
5.  Restart the demisto service on the engine machine.

    `sudo systemctl restart d1`
6.  Verify the configuration of your new Docker network:

[only XSIAM AGENTIX]

    `sudo docker network inspect aws-metadata`

### **Block internal network access**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

        **`sudo docker network inspect aws-metadata`**
*   **Block internal network access**

[/only]

In some cases, you might need to block specific integrations from accessing internal network resources and allow the integrations to access only external IP addresses. We recommend this setting for the Rasterize integration when used to Rasterize untrusted URLs or HTML content, such as those obtained via external emails. With internal network access blocked, a rendered page in the Rasterize integration cannot perform an SSRF or DNS rebind attack to access internal network resources.

1.  Create a new Docker network by running the following command:

    `sudo docker network create -d bridge -o com.docker.network.bridge.name=docker-external external`
2.  Block network access to the host machine for the new Docker network:

    `iptables -I INPUT -i docker-external -d <host private ip> -j DROP`
3.  Block network access to cloud provider instance metadata:

    `sudo iptables -I DOCKER-USER -i docker-external -d 169.254.169.254/32 -j DROP`
4.  Block internal network access:

    `sudo iptables -I DOCKER-USER -i docker-external -d 10.0.0.0/8 -j DROP`

    `sudo iptables -I DOCKER-USER -i docker-external -d 172.16.0.0/12 -j DROP`

    `sudo iptables -I DOCKER-USER -i docker-external -d 192.168.0.0/16 -j DROP`
5. Edit the engine configuration file either by editing the `d1.conf` file, or If you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../configure-engines.md).
6.  Add the following key to run integrations that use the `demisto/chromium` Docker image with the Docker network `external`.

    `"python.pass.extra.keys.demisto/chromium": "--network=external"`
7. Save the changes.
8.  Restart the demisto service on the engine machine.

    `sudo systemctl restart d1`
9.  Verify the configuration of your new Docker network:

[only XSIAM AGENTIX]

    `sudo docker network inspect external`

### **Persist iptables rules**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

        **`sudo docker network inspect external`**
*   **Persist iptables rules**

[/only]

By default, iptables rules are not persistent after a reboot. To ensure your changes are persistent, save the iptables rules by following the recommended configuration for your Linux operating system:

* [Ubuntu](https://help.ubuntu.com/community/IptablesHowTo)
* [Red Hat and related operating system flavors](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/security_guide/sec-setting_and_controlling_ip_sets_using_iptables)
