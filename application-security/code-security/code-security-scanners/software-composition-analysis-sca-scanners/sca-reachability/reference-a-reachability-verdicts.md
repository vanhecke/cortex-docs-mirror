---
description: Reachability verdicts, what each means, and what to do.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Reachability verdicts

| Verdict                     | Meaning                                                                                                                                                                                                      | What to do                                                                                                                                                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Reachable                   | Function level (CVE issues with Function reachability ON): A direct or indirect path reaches the vulnerable function or symbol. Package level (all other cases): your code imports or references the package | Function level: fix first; use the call chains to choose the fix. Package level: the package is in use, so remediate normally. Malicious package: act now                                                          |
| Potentially reachable       | CVE issues only. The package is in use, but the path to the vulnerable function is unproven                                                                                                                  | Treat as reachable, at lower priority                                                                                                                                                                              |
| No usage found              | Function level: no path reaches the vulnerable code, although the package may still be in use. Package level: your code does not use the package                                                             | Deprioritize, but do not suppress: the verdict is recalculated on every periodic scan. Only a package-level verdict marks the package as a cleanup candidate. Never use this verdict to exclude malicious packages |
| Unknown                     | CVE issues only, with Function reachability ON. The vulnerable function was not found in the call graph, and package analysis could not determine whether your code uses the package                         | Check manually whether your code calls the vulnerable function. Unknown does not mean safe                                                                                                                         |
| No verdict (no field shown) | The issue was never analyzed: the scan options are off, no periodic scan has run yet, or the ecosystem is not supported                                                                                      | See [reference-c-troubleshooting](reference-c-troubleshooting "mention")                                                                                                                                           |

**Note**: A reachable verdict covers a direct or indirect path to a function or a symbol. It does not mean your code calls the vulnerable function directly.

#### Verdicts by issue type

| Issue type                          | Possible verdicts                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vulnerability (CVE)                 | All four. The function-level verdict applies when Function reachability is ON and the CVE names a vulnerable function; otherwise the package-level verdict applies. When the vulnerable function cannot be located, the package-level verdict decides: Potentially reachable if your code uses the package, No usage found if it does not, and Unknown only when package use could not be determined |
| Malicious package, operational risk | Reachable or No usage found                                                                                                                                                                                                                                                                                                                                                                          |

#### Scan options

| Package reachability | Function reachability | Result                                                                                    |
| -------------------- | --------------------- | ----------------------------------------------------------------------------------------- |
| Off                  | Cannot be turned on   | No verdicts. Existing verdicts are cleared on the next periodic scan                      |
| On                   | Off                   | Every in-scope issue and asset gets the package-level verdict                             |
| On                   | On                    | CVE issues get the function-level verdict. Everything else gets the package-level verdict |
