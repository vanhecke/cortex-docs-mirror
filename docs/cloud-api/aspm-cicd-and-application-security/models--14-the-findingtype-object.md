# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 14 of 31
## The FindingType object

```yaml
components:
  schemas:
    FindingType:
      enum:
      - CICD_RISKS
      - VULNERABILITY
      - SECRETS
      - IAC_MISCONFIGURATION
      - CODE_WEAKNESS
      - LICENSES
      - OPERATIONAL_RISK
      - MALWARE
      - MALICIOUS_PACKAGE
      - DRIFT
      - ATTESTATION
      - IMAGE_MISCONFIGURATIONS
      - DAST
      type: string
      description: |-
        Type of security finding that a policy or an exception applies to.
        - `CICD_RISKS` — CI/CD pipeline misconfigurations and risks.
        - `VULNERABILITY` — Known vulnerabilities (CVEs) in software packages.
        - `SECRETS` — Hard-coded secrets such as keys and tokens.
        - `IAC_MISCONFIGURATION` — Misconfigurations in infrastructure-as-code templates.
        - `CODE_WEAKNESS` — Weaknesses in source code (SAST).
        - `LICENSES` — Open-source license violations.
        - `OPERATIONAL_RISK` — Operational risks of software packages, such as unmaintained or deprecated packages.
        - `MALWARE` — Malware detected in files or images.
        - `MALICIOUS_PACKAGE` — Packages identified as malicious.
        - `DRIFT` — Differences between infrastructure-as-code and the deployed cloud resources.
        - `ATTESTATION` — Software supply chain attestation findings.
        - `IMAGE_MISCONFIGURATIONS` — Misconfigurations in container images.
        - `DAST` — Findings from dynamic application security testing.
```

## The Omit_PackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp_ object

```yaml
components:
  schemas:
    Omit_PackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp_:
      "$ref": "#/components/schemas/Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__"
    ? Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__
    : properties:
        packageName:
          type: string
        packageManager:
          type: string
        isDeprecated:
          type: boolean
        maintainersNumber:
          type: number
          format: double
        weeklyDownloads:
          type: number
          format: double
        openPrs:
          type: number
          format: double
        isArchived:
          type: boolean
        repoOwnerType:
          type: string
        contributorsNumber:
          type: number
          format: double
        repositoryUrl:
          type: string
        registryUrl:
          type: string
        latestVersionNumber:
          type: string
        numberOfVersions:
          type: number
          format: double
        stars:
          type: number
          format: double
        forks:
          type: number
          format: double
        openIssues:
          type: number
          format: double
        popularity:
          type: string
        maintenance:
          type: string
        operationalRisk:
          type: string
      required:
      - packageName
      - packageManager
      type: object
```

## The PackagesMetadataResponse object

```yaml
components:
  schemas:
    PackagesMetadataResponse:
      allOf:
      - "$ref": "#/components/schemas/Omit_PackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp_"
      - properties:
          updatedTimestamp:
            type: number
            format: double
          firstVersionTimestamp:
            type: number
            format: double
          latestReleaseTimestamp:
            type: number
            format: double
          lastCommitTimestamp:
            type: number
            format: double
        required:
        - updatedTimestamp
        type: object
    Omit_PackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp_:
      "$ref": "#/components/schemas/Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__"
    ? Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__
    : properties:
        packageName:
          type: string
        packageManager:
          type: string
        isDeprecated:
          type: boolean
        maintainersNumber:
          type: number
          format: double
        weeklyDownloads:
          type: number
          format: double
        openPrs:
          type: number
          format: double
        isArchived:
          type: boolean
        repoOwnerType:
          type: string
        contributorsNumber:
          type: number
          format: double
        repositoryUrl:
          type: string
        registryUrl:
          type: string
        latestVersionNumber:
          type: string
        numberOfVersions:
          type: number
          format: double
        stars:
          type: number
          format: double
        forks:
          type: number
          format: double
        openIssues:
          type: number
          format: double
        popularity:
          type: string
        maintenance:
          type: string
        operationalRisk:
          type: string
      required:
      - packageName
      - packageManager
      type: object
```

## The PeriodicScansResponse object

```yaml
components:
  schemas:
    PeriodicScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        repositoryId:
          type: string
          description: ID of the scanned repository
        integrationId:
          type: string
        provider:
          type: string
        scanId:
          type: string
          description: Scan ID
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: Timestamp of the last scan execution
        branchName:
          type: string
          description: The branch analyzed during the scan
        organizationName:
          type: string
          description: The organization owning the repository
        repoName:
          type: string
          description: Name of the scanned repository
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
```

## The Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__ object

```yaml
components:
  schemas:
    ? Pick_PackagesMetadataBq.Exclude_keyofPackagesMetadataBq.lastCommitTimestamp-or-latestReleaseTimestamp-or-firstVersionTimestamp-or-updatedTimestamp__
    : properties:
        packageName:
          type: string
        packageManager:
          type: string
        isDeprecated:
          type: boolean
        maintainersNumber:
          type: number
          format: double
        weeklyDownloads:
          type: number
          format: double
        openPrs:
          type: number
          format: double
        isArchived:
          type: boolean
        repoOwnerType:
          type: string
        contributorsNumber:
          type: number
          format: double
        repositoryUrl:
          type: string
        registryUrl:
          type: string
        latestVersionNumber:
          type: string
        numberOfVersions:
          type: number
          format: double
        stars:
          type: number
          format: double
        forks:
          type: number
          format: double
        openIssues:
          type: number
          format: double
        popularity:
          type: string
        maintenance:
          type: string
        operationalRisk:
          type: string
      required:
      - packageName
      - packageManager
      type: object
```

## The PolicyStatus object

```yaml
components:
  schemas:
    PolicyStatus:
      description: Current status of the policy.
      enum:
      - disabled
      - enabled
      type: string
      default: enabled
```

## The PRScansResponse object

```yaml
components:
  schemas:
    PRScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        pullRequestTitle:
          type: string
        integrationId:
          type: string
        repositoryId:
          type: string
          description: ID of the scanned repository
        scanId:
          type: string
        provider:
          type: string
        userEmail:
          type: string
        blockingPolicyName:
          type: string
        blockingPolicyId:
          type: string
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: The timestamp of the last scan execution
        commitId:
          type: string
          description: The commit included in the PR
        pullRequestStatus:
          "$ref": "#/components/schemas/ScanStatus"
        pullRequestId:
          type: string
          description: The ID of the PR
        branchName:
          type: string
          description: Name of the branch analyzed during the scan
        organizationName:
          type: string
          description: Specifies the organization owning the repository
        repoName:
          type: string
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
    ScanStatus:
      enum:
      - ERROR
      - FAILED
      - IN_PROGRESS
      - PASSED
      - PASSED_WITH_ISSUES
      type: string
      description: |-
        Status of the PR scan. Valid values include:
        - `PASSED`
        - `PASSED_WITH_ISSUES`
        - `BLOCKED`
        - `IN_PROGRESS`
        - `ERROR`
        - `FAILED`
```

## The PublicPolicy object

