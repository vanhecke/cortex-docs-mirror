# Remove an engine

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Engines > Remove an engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/remove-an-engine
Products: cortex-agentix
Summary: Remove a Cortex AgentiX engine from a remote machine.
Remove an engine when it is no longer required.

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
