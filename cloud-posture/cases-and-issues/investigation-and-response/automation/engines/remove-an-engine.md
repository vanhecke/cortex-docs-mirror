---
description: >-
  Remove an engine by running the relevant command, depending on your operating
  system.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Remove an engine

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
