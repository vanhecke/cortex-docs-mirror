---
description: Symptom-based troubleshooting for the Cursor integration.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: Diagnostic and troubleshooting matrix

The matrix below provides symptom-based troubleshooting guidelines for common configuration and execution issues:

| Symptom                          | Probable cause                                                                                                                                                      | Resolution                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 401 Unauthorized / 403 Forbidden | Incorrect API key or key ID, or a key whose role lacks the View (read-only) permission for CLI Tools                                                                | <p>Check the values of CORTEX_API_KEY and CORTEX_KEY_ID, then relaunch Cursor from the terminal with cursor .. Confirm that the key uses the Standard security level and that its role has the View permission for CLI Too.</p><p><br></p>                                                                                                                                    |
| MCP connection failure           | Incorrect API base URL or corporate proxy blocking API gateway                                                                                                      | Check that CORTEX\_API\_BASE\_URL is the API base URL copied from the Cortex Cloud console, then relaunch Cursor from the terminal with cursor .. Check corporate SSL inspection or proxy settings                                                                                                                                                                            |
| Cursor blocks every file write   | Hook execution failure (cortexcli missing from PATH, environment variables unset, or running on Windows)                                                            | Install cortexcli in system `PATH`, confirm the Cortex AppSec plugin is installed, export CORTEX\_API\_BASE\_URL, CORTEX\_API\_KEY, and CORTEX\_KEY\_ID, and launch Cursor via `cursor .` in terminal. Remove plugin on Windows (see [reference-c-enterprise-governance-and-operational-limitations](reference-c-enterprise-governance-and-operational-limitations "mention") |
| Agent ignores context plan       | Agent connected but failed to invoke tool automatically                                                                                                             | Prompt the agent explicitly: `"Call get_security_context_plan before writing code,"` or deploy the `.cursor/rules/cortex.mdc` template in [reference-b-cursor-rule-template-.cursor-rules-cortex.mdc](reference-b-cursor-rule-template-.cursor-rules-cortex.mdc "mention")                                                                                                    |
| Test secret write allowed        | <p>A leftover write-anyway override for the same file path, the hooks are not active, or a manually added hook uses <code>--agent claude-code</code></p><p><br></p> | Delete leftover override files `(rm -f /tmp/cortex_ack_*`), clear the scan cache (`rm -rf "${TMPDIR:-/tmp}/cortex-appsec-cache"`), and retry with a new file name. If the write is still allowed, confirm that the Cortex AppSec plugin is installed, or add the hooks by hand with `--agent cursor`                                                                          |

#### Standalone CLI terminal diagnostic and cache clearing

If hook verification or operational testing yields unexpected results, run the following standalone diagnostic in your terminal outside Cursor to test cortexcli execution directly:

```
# Clear the local 24-hour scan result cache
rm -rf "${TMPDIR:-/tmp}/cortex-appsec-cache"
# Clear leftover write-anyway override files
rm -f /tmp/cortex_ack_*

# Execute direct hook diagnostic simulation
echo '{"hook_event_name":"preToolUse","tool_name":"Write","tool_input":{"file_path":"/tmp/test.py","contents":"AWS_KEY=\"AKIAIOSFODNN7EXAMPLE\""}}'   | CORTEX_HIDE_UPDATE_NOTICE=1 cortexcli --api-base-url "$CORTEX_API_BASE_URL" --api-key "$CORTEX_API_KEY" --api-key-id "$CORTEX_KEY_ID"   code ai-hook --agent cursor --framework secrets

echo "Diagnostic Exit Code: $?"
```

**The output contains an error message**: configuration error, such as a missing variable or an invalid key. The exit code for configuration errors:

* **Exit code** 0: the scanner allowed the content. Confirm that both clearing commands ran, then rerun
* **Command not found**: cortexcli is not in the system `PATH`
