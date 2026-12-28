---
description: Determine whether your code actually calls a vulnerable package or function.
tags:
  - cortex-cloud
  - appsec
---

# SCA reachability

SCA Reachability determines whether application source code actually executes a vulnerable open-source package or function. Static analysis of your code's call graph shows which vulnerable packages and functions your code uses, so you can direct remediation toward risks your code can reach.

### Prerequisites

| Prerequisite                  | Description                                                                                                                                                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| License                       | An active Cortex Cloud license with the Application Security add-on                                                                                                                                                                  |
| VCS integration               | At least one version control integration active with repositories onboarded                                                                                                                                                          |
| SCA scanner enabled           | The SCA scanner must be enabled                                                                                                                                                                                                      |
| Package reachability enabled  | The Package reachability scan option under the SCA scanner configuration must be enabled. Every reachability verdict depends on it.                                                                                                  |
| Function reachability enabled | The Function reachability scan option under the SCA scanner configuration must be enabled to obtain function-level verdicts on CVE issues. **Note**: Package reachability must be enabled as a prerequisite to Function reachability |
| Completed periodic scan       | Reachability analysis runs only during scheduled periodic scans. A repository that has not completed a periodic scan since reachability options were enabled will carry no verdict field                                             |
| Supported ecosystem           | The repository must belong to a supported language and ecosystem - see [#language-and-ecosystem-support](#language-and-ecosystem-support "mention")below                                                                             |

**Note**: To enable the SCA scanner, and to configure reachability settings, refer to [scan-settings](../../../settings/application-security-settings/scan-settings "mention").

### Core capabilities

* **Backlog reduction**: Separates vulnerabilities in packages your code uses from those in packages it does not appear to use, without hiding either
* **Contextual prioritization**: Feeds function-level verdicts on CVE issues into Urgency
* **Auditable call chains**: Records sample call chains from your code to the vulnerable function on reachable CVE issues
* **Policy governance**: Uses reachability as a condition in AppSec policies

### Supported scope and ecosystems

#### Analysis scope

* **Package-level reachability**: Supported for CVE, malicious packages, and operational risk issues, and for Software Package assets in Inventory > All Assets > Software Packages
* **Function-level reachability**: Supported exclusively for CVE vulnerabilities

#### Execution triggers

* Periodic scans only: Reachability analysis runs exclusively during scheduled periodic background scans. Reachability analysis does not run during pull request, CI/CD, or on-demand scans

#### Language and ecosystem support

* **Supported ecosystems**: JavaScript and TypeScript repositories resolving dependencies via npm, Yarn, or Bower
* **Supported manifests** / **Lockfiles**: package.json with package-lock.json, npm-shrinkwrap.json, or yarn.lock; or bower.json for Bower. A repository without a lockfile is installed fresh with npm, so the analyzed versions may differ from those the scan reported

**Note**: Unsupported ecosystems: Repositories built with other package managers or languages (such as Java, Go or Python) are not currently supported. Issues from those repositories carry no reachability verdict. The issues table displays them as Unknown.

### Core concepts: Architecture, dependency hierarchy and verdict tiers

* **Direct dependency**: A package your project declares in its manifest file
* **Transitive dependency**: A package pulled in by a direct dependency
* **OSS entry point**: The point in your code that calls a direct dependency
* **Vulnerable sink**: The vulnerable function named by the CVE
* **Dependency depth**: The number of packages the call chain passes through after the direct dependency
* **Reachable**: Your code reaches the vulnerable function, or uses the package
* **Potentially reachable**: Your code uses the package, but no call path to the function was proven. CVE issues only
* **No Usage Found**: No path from your code to the package or function was found
* **Unknown**: The function could not be located and package use could not be determined. CVE issues only

For verdict meanings, labels, and what to do, see [reference-a-reachability-verdicts](sca-reachability/reference-a-reachability-verdicts "mention").
