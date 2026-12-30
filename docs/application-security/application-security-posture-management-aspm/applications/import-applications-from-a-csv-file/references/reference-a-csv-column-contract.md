# Reference A: CSV column contract

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Import applications from a CSV file > References > Reference A: CSV column contract
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/references/reference-a-csv-column-contract
Products: cortex-cloud, appsec
Summary: Every column the CSV import accepts, in the required order.
This appendix lists every column the import parser accepts, in the required order.

The header row must match the contract exactly — the same column names, in the same order, with no additional or missing columns. A mismatch fails the entire file with INVALID_CSV_HEADERS.

The five key columns — name, provider, section, filterType, and criteriaValues — identify the application. Import never changes them. The Changeable by import column marks the 15 columns an import can change on an existing application.

The Empty cell on update column states what an empty cell does to an existing application when the row updates that application. On a row that creates an application, an empty optional cell leaves the field unset or applies the same default.

**1**
- Column: name
- Required: ✓
- Type: Single value
- Carries: Key
- Notes: The application name. Must be non-empty.
- Changeable by import: ✗
- Empty cell on update: —

**2**
- Column: description
- Required: ✗
- Type: Single value
- Carries: Descriptive
- Notes: Free text.
- Changeable by import: ✓
- Empty cell on update: Cleared

**3**
- Column: provider
- Required: ✓
- Type: Single value
- Carries: Key (asset selection)
- Notes: Must be valid for the chosen section. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values).
- Changeable by import: ✗
- Empty cell on update: —

**4**
- Column: section
- Required: ✓
- Type: Single value
- Carries: Key (asset selection)
- Notes: code or run.
- Changeable by import: ✗
- Empty cell on update: —

**5**
- Column: filterType
- Required: ✓
- Type: Single value
- Carries: Key (asset selection)
- Notes: Must be valid for the chosen section. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values).
- Changeable by import: ✗
- Empty cell on update: —

**6**
- Column: criteriaValues
- Required: ✓
- Type: Multi-value
- Carries: Key (asset selection)
- Notes: At least one value. Format depends on filterType. See [Reference B](https://docs.google.com/document/d/1T8UzgXhcyfeSdIkma3JIjtkiqe9pijSQ7NVdxL6uvN4/edit#reference-b-asset-selection-values).
- Changeable by import: ✗
- Empty cell on update: —

**7**
- Column: businessCriticality
- Required: ✗
- Type: Single value
- Carries: Risk posture
- Notes: Critical, High, Medium, Low. Consumed by Urgency as Application Criticality.
- Changeable by import: ✓
- Empty cell on update: Reset to Medium

**8**
- Column: status
- Required: ✗
- Type: Single value
- Carries: Operational state
- Notes: ACTIVE, SUNSET, DEMO, DORMANT, IN_DEVELOPMENT.
- Changeable by import: ✓
- Empty cell on update: Reset to ACTIVE

**9**
- Column: type
- Required: ✗
- Type: Multi-value
- Carries: Operational state
- Notes: SAAS, MOBILE, AI, DESKTOP, OTHER.
- Changeable by import: ✓
- Empty cell on update: Reset to SAAS

**10**
- Column: businessUnit
- Required: ✗
- Type: Single value
- Carries: Ownership
- Notes: Free text.
- Changeable by import: ✓
- Empty cell on update: Cleared

**11**
- Column: businessOwners
- Required: ✗
- Type: Multi-value
- Carries: Ownership
- Notes: Free text entries. Email addresses and group names are both accepted.
- Changeable by import: ✓
- Empty cell on update: Cleared

**12**
- Column: vpEngOwners
- Required: ✗
- Type: Multi-value
- Carries: Ownership
- Notes: Free text entries.
- Changeable by import: ✓
- Empty cell on update: Cleared

**13**
- Column: securityChampionOwners
- Required: ✗
- Type: Multi-value
- Carries: Ownership
- Notes: Free text entries.
- Changeable by import: ✓
- Empty cell on update: Cleared

**14**
- Column: devopsItOwners
- Required: ✗
- Type: Multi-value
- Carries: Ownership
- Notes: Free text entries.
- Changeable by import: ✓
- Empty cell on update: Cleared

**15**
- Column: notificationLink
- Required: ✗
- Type: Single value
- Carries: Routing
- Notes: Free text. One value per application.
- Changeable by import: ✓
- Empty cell on update: Cleared

**16**
- Column: ticketingLink
- Required: ✗
- Type: Single value
- Carries: Routing
- Notes: Free text. One value per application.
- Changeable by import: ✓
- Empty cell on update: Cleared

**17**
- Column: deploymentType
- Required: ✗
- Type: Multi-value
- Carries: Operational state
- Notes: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A.
- Changeable by import: ✓
- Empty cell on update: Reset to N/A

**18**
- Column: dataClassification
- Required: ✗
- Type: Single value
- Carries: Risk posture
- Notes: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN.
- Changeable by import: ✓
- Empty cell on update: Reset to UNKNOWN

**19**
- Column: applicationExposure
- Required: ✗
- Type: Single value
- Carries: Risk posture
- Notes: EXTERNAL, INTERNAL, UNKNOWN.
- Changeable by import: ✓
- Empty cell on update: Reset to UNKNOWN

**20**
- Column: tags
- Required: ✗
- Type: Multi-value
- Carries: Custom attributes
- Notes: key:value pairs. Maximum seven tags per application.
- Changeable by import: ✓
- Empty cell on update: Cleared

Four separate ownership fields are provided so that the accountable party at each tier is recorded against the application and can be filtered on.

Multi-value cells. Separate multiple values in one cell with the pipe character `|`. Values are trimmed, and empty segments are discarded.
