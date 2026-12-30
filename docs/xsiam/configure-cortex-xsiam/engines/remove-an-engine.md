# Remove an engine

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Remove an engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/remove-an-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/remove-an-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/remove-an-engine
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/remove-an-engine
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Remove a Cortex XSIAM engine safely from its host and tenant configuration.

You can remove an engine when it is no longer needed.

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
