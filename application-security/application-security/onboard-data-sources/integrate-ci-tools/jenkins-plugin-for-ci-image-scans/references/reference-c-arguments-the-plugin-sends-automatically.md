---
description: Arguments the plugin sends to the Cortex CLI on every scan.
tags:
  - cortex-cloud
  - appsec
---

# Reference C: Arguments the plugin sends automatically

The plugin sends the following to the Cortex Unified CLI on every scan. None of these are configurable on the build step.

| **Argument**           | **Value**                                                              | **Why the plugin sends the argument**                                                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Output format          | json                                                                   | Machine-readable findings are required for the severity gate and for the findings tables on the build page. Fixing the output format is what makes Fail build on severity possible |
| Scan name              | The value of Scan name, or the image reference when Scan name is blank | Every scan reaches the tenant with a name                                                                                                                                          |
| CI pipeline identifier | The Jenkins job name                                                   | Correlates the scan to the originating job in the Cortex Cloud console                                                                                                             |
| CI build identifier    | The Jenkins build number                                               | Correlates the scan to the specific build in the Cortex Cloud console                                                                                                              |

The scan target is always the final argument the plugin sends.

**Note**: The plugin does not send a severity filter to the Cortex Unified CLI. The plugin evaluates Fail build on severity locally, against the parsed findings. A severity filter applied by the Cortex Unified CLI would be suppressed when results upload to the tenant, so local evaluation is what allows the gate to work in every upload mode.

<br>
