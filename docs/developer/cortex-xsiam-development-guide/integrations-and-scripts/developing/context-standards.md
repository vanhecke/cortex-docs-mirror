# Context standards

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Developing > Context standards
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/developing/context-standards
Products: cortex-xsiam
Summary: Cortex XSIAM standards for structuring context data returned by integration commands and scripts.
Cortex XSIAM stores command and script results as JSON context. In issues, results are stored in the issue’s investigation context; when commands run in the playground, results are stored in the playground context. For example, `!whois query="cnn.com"` returns data and stores the result in context.

The context stores results from every integration command and automation script. It is JSON storage for each issue. Whether you run a command from the command-line interface (CLI) or a playbook task, Cortex XSIAM stores the result in the issue or playground context.

> **Note:** These context standards do not describe case fields or case context. An issue may be linked to a case, but the case has separate context.

New integrations must return entry context that follows this standard, in addition to vendor-specific context.

Use this structure:

```json
  {
  "Object": {
    ...
  },
  "Vendor": {
    "Object": {
      ...
    }
  }

}
```

Some standard objects are [mandatory](#UUID-57b3a4f0-fd98-9b0f-af6e-aa954c13889d) and enforced in code. Others are [recommended](#UUID-eeb80244-d0a7-99b5-4ab6-2cdd8abedb2b).


## Parts

- [Part 2](context-standards--02-mandatory-cortex-xsiam-context-standards.md)
- [Part 3](context-standards--03-part-3.md)
- [Part 4](context-standards--04-part-4.md)
- [Part 5](context-standards--05-recommended-cortex-xsiam-context-standards.md)
