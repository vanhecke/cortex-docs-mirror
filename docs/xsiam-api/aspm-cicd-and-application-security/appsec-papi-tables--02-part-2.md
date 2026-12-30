# Additional References

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Additional References
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/appsec-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/appsec-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/aspm-cicd-and-application-security/appsec-papi-tables
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Part: 2 of 3

**Is AI/ML**
- Field Name (SEARCH_FIELD): Is AI/ML
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: true, false
- Description: Identifies libraries and frameworks associated with AI and Machine Learning (for example, PyTorch, TensorFlow)
- Relevant Finding Types: VULNERABILITY, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Is derived**
- Field Name (SEARCH_FIELD): Is derived
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: true, false
- Description: Whether the vulnerability is derived
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Is Kev**
- Field Name (SEARCH_FIELD): Is Kev
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: true (Yes), false (No)
- Description: Filters for vulnerabilities listed in the CISA Known Exploited Vulnerabilities catalog
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): both

**Is Root**
- Field Name (SEARCH_FIELD): Is Root
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: true, false
- Description: Whether the vulnerability is in the root layer
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Language**
- Field Name (SEARCH_FIELD): Language
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, Java, Python, Go, JavaScript)
- Description: Filters findings based on the programming language where the issue was detected
- Relevant Finding Types: CODE_WEAKNESS
- Relevant For (code/image/both): code

**Layer ID**
- Field Name (SEARCH_FIELD): Layer ID
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (SHA-256 hash)
- Description: Filters findings based on the specific filesystem layer of a container image
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**License Category**
- Field Name (SEARCH_FIELD): License Category
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Weak copyleft, Strong copyleft, Non permissive
- Description: Groups packages by their legal risk or permission category
- Relevant Finding Types: LICENSES
- Relevant For (code/image/both): code

**License Type**
- Field Name (SEARCH_FIELD): License Type
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Artistic-1.0, Artistic-2.0, APSL, AGPL-1.0, AGPL-3.0, GPL-2.0, LGPL-2.0, LGPL-2.1, LGPL-3.0, MPL-1.1, MPL-2.0, EPL-1.0, EPL-2.0, CDDL-1.0, BUSL-1.1, MS-RL, OSL-3.0, CC-BY-SA-4.0, and more
- Description: Filters by the specific name of the legal license assigned to a package
- Relevant Finding Types: LICENSES
- Relevant For (code/image/both): code

**Maintained**
- Field Name (SEARCH_FIELD): Maintained
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Infrequently Maintained, Moderately Maintained, Frequently Maintained
- Description: Package maintenance activity level
- Relevant Finding Types: OPERATIONAL_RISK
- Relevant For (code/image/both): code

**Malware Verdict**
- Field Name (SEARCH_FIELD): Malware Verdict
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Malware, Grayware
- Description: Indicates whether detected software is confirmed malicious (Malware) or potentially unwanted (Grayware)
- Relevant Finding Types: MALWARE
- Relevant For (code/image/both): image

**Operating System**
- Field Name (SEARCH_FIELD): Operating System
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, Linux, Windows)
- Description: The broad name of the OS
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Operating System Distribution**
- Field Name (SEARCH_FIELD): Operating System Distribution
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, Ubuntu, RedHat, Debian)
- Description: The specific flavor of the OS
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Operating System Distro Release**
- Field Name (SEARCH_FIELD): Operating System Distro Release
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, 22.04, 8.5)
- Description: The specific version or point release of the distribution
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Operating System Family**
- Field Name (SEARCH_FIELD): Operating System Family
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, Debian-based, RHEL-based)
- Description: Groups OS versions by their common ancestry
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**OWASP Category**
- Field Name (SEARCH_FIELD): OWASP Category
- Data Type (DATA_TYPE): ARRAY
- Allowed SEARCH_TYPE Values: EQ, NEQ, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, A01:2021-Broken Access Control)
- Description: Maps findings to the OWASP Top 10 web application security risks
- Relevant Finding Types: CODE_WEAKNESS
- Relevant For (code/image/both): code

**Package Dependency**
- Field Name (SEARCH_FIELD): Package Dependency
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Direct, Transitive
- Description: Allows filtering by the relationship of a package — whether it is a direct dependency or a transitive (indirect) one
- Relevant Finding Types: VULNERABILITY, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Package Deprecated**
- Field Name (SEARCH_FIELD): Package Deprecated
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: true (Yes), false (No)
- Description: Filters for packages officially marked as deprecated or end-of-life by their maintainers
- Relevant Finding Types: VULNERABILITY, LICENSES, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Package File Creation Time**
- Field Name (SEARCH_FIELD): Package File Creation Time
- Data Type (DATA_TYPE): TIMESTAMP
- Allowed SEARCH_TYPE Values: EQ, NEQ, LT, LTE, GT, GTE
- Possible SEARCH_VALUE: Timestamp
- Description: Filters based on when the package file was first generated or built
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Package Licenses**
- Field Name (SEARCH_FIELD): Package Licenses
- Data Type (DATA_TYPE): ARRAY
- Allowed SEARCH_TYPE Values: EQ, NEQ, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, MIT, Apache 2.0)
- Description: Filters by the specific legal license assigned to a package
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Package Maintained**
- Field Name (SEARCH_FIELD): Package Maintained
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Infrequently Maintained, Moderately Maintained, Frequently Maintained
- Description: Filters based on the activity level of the package's repository
- Relevant Finding Types: VULNERABILITY, LICENSES, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Package Name**
- Field Name (SEARCH_FIELD): Package Name
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS, STARTS_WITH
- Possible SEARCH_VALUE: Free STRING (for example, openssl, lodash, log4j-core)
- Description: Filters by the name of the specific library or software component
- Relevant Finding Types: VULNERABILITY, LICENSES, OPERATIONAL_RISK, MALICIOUS_PACKAGE
- Relevant For (code/image/both): both

**Package Operational Risk**
- Field Name (SEARCH_FIELD): Package Operational Risk
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Low, Medium, High
- Description: Evaluates the long-term viability of a package based on community health, update frequency, and maintenance history
- Relevant Finding Types: VULNERABILITY, LICENSES, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Package Popularity**
- Field Name (SEARCH_FIELD): Package Popularity
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Low, Medium, High
- Description: Identifies packages based on their adoption metrics. Low popularity can signal higher supply chain risk
- Relevant Finding Types: VULNERABILITY, LICENSES, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Package PURL**
- Field Name (SEARCH_FIELD): Package PURL
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, pkg:npm/lodash@4.17.21)
- Description: Filters by the Package URL (PURL), a standardized package identifier
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Package Type**
- Field Name (SEARCH_FIELD): Package Type
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: NODE_JS, GEM, PYTHON, JAR, PACKAGE, WINDOWS, BINARY, NUGET, GO, APP, UNKNOWN
- Description: The ecosystem the package belongs to
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Package Version**
- Field Name (SEARCH_FIELD): Package Version
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, LT, GT
- Possible SEARCH_VALUE: Free STRING (for example, 1.2.3, <2.0.0)
- Description: Targets specific versions or ranges of a software package
- Relevant Finding Types: VULNERABILITY, LICENSES, OPERATIONAL_RISK, MALICIOUS_PACKAGE
- Relevant For (code/image/both): both

**PackageName**
- Field Name (SEARCH_FIELD): PackageName
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: N/A (hidden)
- Possible SEARCH_VALUE: Free STRING
- Description: Package name
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): both

**PackageVersion**
- Field Name (SEARCH_FIELD): PackageVersion
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: N/A (hidden)
- Possible SEARCH_VALUE: Free STRING
- Description: Package version
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): both

**Platform ID**
- Field Name (SEARCH_FIELD): Platform ID
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, x86_64, arm64)
- Description: Filters by the specific underlying hardware or cloud architecture
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Popularity**
- Field Name (SEARCH_FIELD): Popularity
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Low, Medium, High
- Description: Package popularity based on adoption metrics
- Relevant Finding Types: OPERATIONAL_RISK
- Relevant For (code/image/both): code

**Provider**
- Field Name (SEARCH_FIELD): Provider
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Gitlab CI, Azure Pipelines, Github Actions, Circle CI, Jenkins
- Description: CI/CD provider
- Relevant Finding Types: CICD_RISKS
- Relevant For (code/image/both): code

**Reachability**
- Field Name (SEARCH_FIELD): Reachability
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Reachable, Potentially Reachable, No Usage Found, Unknown
- Description: Filters findings based on whether the vulnerable code is reachable and executable within the application
- Relevant Finding Types: VULNERABILITY, OPERATIONAL_RISK, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Remediation**
- Field Name (SEARCH_FIELD): Remediation
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING
- Description: Filters by the action required to resolve a vulnerability
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

**Repository File Path**
- Field Name (SEARCH_FIELD): Repository File Path
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING
- Description: Filters based on the specific location of a file within your source code repository
- Relevant Finding Types: VULNERABILITY, SECRETS, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Respect Developer Suppression**
- Field Name (SEARCH_FIELD): Respect Developer Suppression
- Data Type (DATA_TYPE): BOOLEAN
- Allowed SEARCH_TYPE Values: EQ
- Possible SEARCH_VALUE: true (Yes), false (No)
- Description: Determines whether findings suppressed by developers are considered during policy evaluation. Yes: Suppressed findings are excluded. No: All findings are evaluated, including developer-suppressed ones
- Relevant Finding Types: VULNERABILITY, SECRETS, IAC_MISCONFIGURATION, CODE_WEAKNESS, LICENSES, OPERATIONAL_RISK, MALICIOUS_PACKAGE
- Relevant For (code/image/both): code

**Risk Factors**
- Field Name (SEARCH_FIELD): Risk Factors
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING
- Description: Targets specific characteristics of a risk impact (for example, CWE Top 25, Found in History, Has a Fix)
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): code

**RiskFactors**
- Field Name (SEARCH_FIELD): RiskFactors
- Data Type (DATA_TYPE): ARRAY
- Allowed SEARCH_TYPE Values: EQ, NEQ, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS
- Possible SEARCH_VALUE: Critical severity, High severity, Medium severity, Has fix, Remote execution, DoS - Low, DoS - High, Recent vulnerability, Exploit exists - in the wild, Exploit exists - POC, Attack complexity: low, Attack vector: network
- Description: Risk factors from normalized vulnerability fields
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): both

**Secret Type**
- Field Name (SEARCH_FIELD): Secret Type
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Dynamic
- Description: Filters findings by the category of the exposed secret or the service it belongs to (for example, AWS Access Key, Stripe API Token)
- Relevant Finding Types: SECRETS
- Relevant For (code/image/both): image

**Secret Validity**
- Field Name (SEARCH_FIELD): Secret Validity
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: No Validation, Privileged, Valid, Invalid, Unavailable
- Description: Filters based on whether the detected secret is still active and usable
- Relevant Finding Types: SECRETS
- Relevant For (code/image/both): code

**Severity**
- Field Name (SEARCH_FIELD): Severity
- Data Type (DATA_TYPE): ENUM
- Allowed SEARCH_TYPE Values: EQ, NEQ
- Possible SEARCH_VALUE: Critical, High, Medium, Low
- Description: Filters findings by their assigned risk impact level (for example, Critical, High, Medium, or Low)
- Relevant Finding Types: VULNERABILITY, SECRETS, IAC_MISCONFIGURATION, CODE_WEAKNESS, LICENSES, OPERATIONAL_RISK, CICD_RISKS, MALICIOUS_PACKAGE, DRIFT, ATTESTATION
- Relevant For (code/image/both): code

**Software Package Name**
- Field Name (SEARCH_FIELD): Software Package Name
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: N/A (hidden)
- Possible SEARCH_VALUE: Free STRING
- Description: Software package name
- Relevant Finding Types: OPERATIONAL_RISK
- Relevant For (code/image/both): code

**Software Package Version**
- Field Name (SEARCH_FIELD): Software Package Version
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: N/A (hidden)
- Possible SEARCH_VALUE: Free STRING
- Description: Software package version
- Relevant Finding Types: OPERATIONAL_RISK
- Relevant For (code/image/both): code

**Source**
- Field Name (SEARCH_FIELD): Source
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING (for example, semgrep, checkmarx)
- Description: Identifies the origin tool that reported the finding
- Relevant Finding Types: CODE_WEAKNESS
- Relevant For (code/image/both): code

**Type ID**
- Field Name (SEARCH_FIELD): Type ID
- Data Type (DATA_TYPE): STRING
- Allowed SEARCH_TYPE Values: EQ, NEQ, CONTAINS, NCONTAINS
- Possible SEARCH_VALUE: Free STRING
- Description: Filters by the unique identifier for a specific category of finding (finding type id)
- Relevant Finding Types: VULNERABILITY
- Relevant For (code/image/both): image

