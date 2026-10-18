---
description: Remove a Cortex XSIAM engine safely from its host and tenant configuration.
---

# Remove an engine

You can remove an engine when it is no longer needed.

*   Run one of the following commands according to your operating system:

    | Installation | Command                                                                                                                                                                    |
    | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | RPM          | <p>Get the full package: <code>rpm -qa | grep -i ^d1_*</code></p><p>Remove the package: <code>rpm -evv d1_ </code><em><code>&#x3C;package name></code></em></p>            |
    | DEB          | <p>Get the full package: <code>dpkg-query -W -f='${Package}' d1_*</code></p><p>Remove the package: <code>dpkg --purge </code><em><code>&#x3C;package name></code></em></p> |
    | SH           | Remove an Engine: `sudo`` `_`<engine-file-path>`_` ``-- -purge`                                                                                                            |
