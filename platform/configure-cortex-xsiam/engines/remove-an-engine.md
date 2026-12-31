# Remove an engine
> Remove a Cortex engine safely from its host and tenant configuration.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/remove-an-engine, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/remove-an-engine, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/remove-an-engine, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/remove-an-engine, cortex-agentix/configure-cortex-agentix/engines/remove-an-engine

[only XSIAM XDR CLOUD-PM CLOUD-RT]

You can remove an engine when it is no longer needed.

[/only]

[only AGENTIX]

Remove an engine when it is no longer required.

[/only]

Run the commands for the way you installed the engine.

## RPM

1.  Find the full package name:

    ```bash
    rpm -qa | grep d1
    ```
2.  Remove the package:

    ```bash
    sudo rpm -e <package_name>
    ```

## DEB

1.  Find the full package name:

    ```bash
    dpkg-query -W -f='${Package}\n' 'd1_*'
    ```
2.  Remove the package:

    ```bash
    sudo dpkg --purge <package_name>
    ```

## Shell script (SH)

Run the original installer script with the purge flag:

```bash
sudo <engine_file_path> -- -purge
```
