# Context and outputs

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Developing > Context and outputs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/developing/context-and-outputs
Products: cortex-xsiam
Summary: Cortex XSIAM context maps and outputs for integrations and playbooks.
The context is a map (dictionary) / JSON object that is created for each case and is used to store structured results from integration commands and automation scripts. Context keys are strings and the values can be strings, numbers, objects, and arrays/lists.

The main use of the context is to pass data between playbook tasks. One task stores its output in the context and another task reads that output from the context and uses it.

For example, the **ThreatStream** integration includes the `threatstream-analysis-report` command, which returns the report of a file or URL that was submitted to the sandbox.


## Parts

- [Part 2](context-and-outputs--02-cortex-xsiam-integration-context-and-outputs.md)
- [Part 3](context-and-outputs--03-integration-context-output-use-cases.md)
- [Part 4](context-and-outputs--04-reputation-commands-usually-should-return-dbotscore-object-h.md)
