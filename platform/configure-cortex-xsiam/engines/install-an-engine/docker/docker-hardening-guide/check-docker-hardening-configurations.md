# Check Docker hardening configurations
> Verify Docker hardening settings for secure Cortex engine deployments.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/docker-hardening-guide/check-docker-hardening-configurations, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-hardening-guide/check-docker-hardening-configurations, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/check-docker-hardening-configurations, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/check-docker-hardening-configurations, cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide/check-docker-hardening-configurations

Check your Docker hardening configurations on an engine by running the **`!DockerHardeningCheck`** command in the Case/Issue War Room CLI. The results show the following:

* Non-root User
* Memory
* File descriptors
* CPUs
* PIDs

Before running the command, ensure that your engine is up and running.

[only XSIAM AGENTIX]

1. Update the `DockerHardeningCheck` script to run on the engine.
   1. Go to Investigation & Response → Automation → Scripts → DockerHardeningCheck → Settings.
   2. In the Run on field, select Single engine and from the list, select the engine you want to run the script.
   3. Save the script.
2. Verify the Docker container has been hardened according to recommended settings. In the Case/Issue War Room CLI, run the `!DockerHardeningCheck` command.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

1. Update the **`DockerHardeningCheck`** script to run on the engine.
   1. Go to Investigation & Response → Automation → Scripts → DockerHardeningCheck → Settings.
   2. In the Run on field select Single engine and from the list, select the engine you want to run the script.
   3. Save the script.
2. Verify the Docker container has been hardened according to recommended settings. In the Case/Issue War Room CLI, run the **`!DockerHardeningCheck`** command.

[/only]
