# Models
Applies to: XDR CLOUD
src: xdr-api/detection-rules-management/models, cortex-cloud-api/detection-rules-management/models

## The AssetScope object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)

## The CloudType object

Schemas:
- `CloudType` (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)
  - (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)

## The ColumnDefinition object

Schemas:
- `ColumnDefinition` (object)
  - `ALLOWED_FILTERS` (array of object)
  - `AUTOCOMPLETE_SUPPORTED` (boolean)
  - `COLUMN_TYPE` (string)
  - `DATA_TYPE` (string)
  - `DISABLE_TRANSLATE_ENUM` (boolean)
  - `ENABLES_COLUMNS` (object)
    - (any key: )
  - `EXTRA_FIELDS` (array of object)
  - `FIELD_NAME` (string)
  - `FIELD_PRETTY_NAME` (string)
  - `FIELD_TITLE` (object)
    - (any key: )
  - `FILTERABLE` (boolean)
  - `FILTER_PARAMS` (`FilterParams`)
  - `HIGHLIGHT` (object)
    - (any key: )
  - `HISTOGRAM_SUPPORTED` (boolean)
  - `IS_HIDDEN` (boolean)
  - `IS_JSON_VALUE` (boolean)
  - `IS_MULTI_VALUE` (boolean)
  - `ORDER_POSITION` (integer int32)
  - `SORTABLE` (boolean)
  - `STACKING_VIEW_DEF` (object)
    - (any key: )
  - `TOOLTIP` (object)
    - (any key: )
- `EnumValue` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `FilterParams` (object)
  - `ENUM_VALUES` (array of `EnumValue`)
  - `EXPAND_TREE_ON_SEARCH` (boolean)
  - `HIGHLIGHT_TYPEAHEAD` (boolean)
  - `IS_COUNTABLE` (boolean)
  - `WILDCARD_FILTERABLE` (boolean)

## The ComplianceMetadata object

Schemas:
- `ComplianceMetadata` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard

## The ComplianceMetadata1 object

Schemas:
- `ComplianceMetadata1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard

## The ComplianceMetadataRequest object

Schemas:
- `ComplianceMetadataRequest` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string, required, pattern `\S`): Compliance control identifier

## The ComplianceMetadataRequest1 object

Schemas:
- `ComplianceMetadataRequest1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier

## The CreateRuleRequest object

Schemas:
- `ComplianceMetadataRequest` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string, required, pattern `\S`): Compliance control identifier
- `CreateRuleRequest` (object): Request body for creating a detection rule
  - Request body for creating a detection rule
  - `asset_types` (array of string, required, minItems 1, maxItems 1, items pattern `\S`): Array with single asset type identifier (exactly one required)
  - `class` (string, pattern `\S`): Rule class - Must be 'config' (CSPM)
  - `compliance_metadata` (array of `ComplianceMetadataRequest`, maxItems 100): List of compliance metadata with control IDs
  - `description` (string, maxLength 2000): Detailed rule description
  - `enabled` (boolean): Rule enabled status (default: true)
  - `labels` (array of string, maxItems 50, items maxLength 100): Custom labels (max 50, each max 100 chars)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataRequest`
    - (): Metadata containing issue information
  - `name` (string, required, maxLength 255, pattern `\S`): Unique rule name
  - `query` (required): Query object containing XQL
    - allOf:
      - `QueryRequest`
    - (): Query object containing XQL
  - `severity` (string, required, pattern `\S`): Rule severity (low, medium, high, critical, informational)
  - `type` (string): Rule type - Must be 'DETECTION' (can be inferred if not provided)
- `IssueRequest` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `MetadataRequest` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest`
    - (): Issue information
- `QueryRequest` (object): Query object
  - Query object
  - `xql` (string, required, pattern `\S`): Valid XQL query string

## The DetectionRuleBffWrapper object

Schemas:
- `CloudType` (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)
  - (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)
- `DetectionRuleBffWrapper` (object)
  - `DATA` (array of `DetectionRuleDomain`): List of detection rules
  - `FILTER_COUNT` (integer int64): Count of detection rules matching the filter criteria
  - `TOTAL_COUNT` (integer int64): Total number of rules present in the service
- `DetectionRuleDomain` (object): Detection rule domain object containing all rule properties
  - Detection rule domain object containing all rule properties
  - `additionalFields` (object): Extra module specific metadata for the rule if required. Module can decide the format of json object but number of keys must be less than 50.
    - (any key: )
  - `assetType` (string): This is platform asset type id associated with detection rule
  - `assetTypes` (array of string): This is platform asset type id associated with detection rule
  - `cloneable` (boolean): Indicates if this rule can be cloned in query builder
  - `cloudType` (required): Cloud Type associated with a detection rule
    - allOf:
      - `CloudType`
    - (): Cloud Type associated with a detection rule
  - `complianceStandards` (["array","null"]): The Compliance Standards for the rule
  - `controlIds` (["array","null"]): The Compliance Control Ids for the rule
  - `createdBy` (string): User name or identifier who initially created the detection rule
  - `createdOn` (integer int64): Attribute indicating when the detection rule is created
  - `criticalPaths` (object): Critical Paths
    - (any key: )
  - `description` (string, required): Conditional. Only required when creating a new detection rule
  - `enabled` (boolean, default `true`): This field specified if rule is active or disabled
  - `endTs` (integer int64): Attribute indicating if detection rule should be be disabled after a certain timestamp
  - `enhancedRemediation` (boolean): Indicates if enhanced remediation is available for a specific detection rule
  - `excluded` (boolean, default `false`): This field specified if rule is excluded from default policy
  - `findingCategories` (array of string): Finding Categories
  - `findingTypeId` (integer int32): Unique finding type id platform attribute related to xdm finding type
  - `findingTypes` (array of string): Finding Types
  - `id` (): Unique detection rule identifier
    - allOf:
      - `UUID`
    - (): Unique detection rule identifier
  - `labels` (["array","null"], maxItems 50, items maxLength 100): Conditional. Only required when creating a new detection rule
  - `lastModifiedBy` (string, required, minLength 1): This is unique identifier of the user who created/last updated the detection rule
  - `lastModifiedOn` (integer int64): Attribute indicating when the detection rule last created/modified
  - `module` (required): Conditional. Only required when creating a new detection rule
    - allOf:
      - `SupportedModule`
    - (): Conditional. Only required when creating a new detection rule
  - `name` (string, required): Conditional. Unique rule name, only required when creating a new detection rule
  - `query` (object, required): Conditional.This is the rule definition query described as an json object. The module can choose the parameters according to the use case. Only required when creating a new detection rule
    - (any key: )
  - `recommendation` (string): Steps/description for resolving the issue, usually it is detailed blob of text writeup
  - `remediation` (object): Actionable remediation steps to resolve the issue. Modules can decide the schema of the json object based on use case
    - (any key: )
  - `ruleExists` (boolean, default `false`): Indicates if a detection rule with same name already exists. Note: If true, rule will not be persisted.
  - `severity` (required): Conditional. It represents rules criticality and only required when creating a new detection rule
    - allOf:
      - `Severity`
    - (): Conditional. It represents rules criticality and only required when creating a new detection rule
  - `sourceId` (string): This is the unique identifier if provided and module needs to maintain it but an optional parameter, preferred format is module_name_<UUID> If source_id is not provided it will be kept empty
  - `startTs` (integer int64): Attribute indicating if detection rule should be be enabled at a certain timestamp
  - `subTypes` (array of `SubType`): Conditional. Only required when creating a new detection rule
  - `systemDefault` (boolean, default `false`): This specifies if the rule is out of box rule
  - `type` (required): Conditional. Only required when creating a new detection rule
    - allOf:
      - `RuleType`
    - (): Conditional. Only required when creating a new detection rule
  - `validateQuery` (boolean, default `false`): Indicates if a detection rule should only be validated for structure and semantics. Note: If true, rule will not be persisted.
- `RuleType` (string, enum: config, attack_path, network_reachability, identity, data, AI)
  - (string, enum: config, attack_path, network_reachability, identity, data, AI)
- `Severity` (string, enum: informational, low, medium, high, critical)
  - (string, enum: informational, low, medium, high, critical)
- `SubType` (string, enum: build, run, permissions)
  - (string, enum: build, run, permissions)
- `SupportedModule` (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)
  - (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)
- `UUID` (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)
  - (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)

## The DetectionRuleDomain object

Schemas:
- `CloudType` (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)
  - (string, enum: all, aws, azure, gcp, alibaba_cloud, oci, other, ibm)
- `DetectionRuleDomain` (object): Detection rule domain object containing all rule properties
  - Detection rule domain object containing all rule properties
  - `additionalFields` (object): Extra module specific metadata for the rule if required. Module can decide the format of json object but number of keys must be less than 50.
    - (any key: )
  - `assetType` (string): This is platform asset type id associated with detection rule
  - `assetTypes` (array of string): This is platform asset type id associated with detection rule
  - `cloneable` (boolean): Indicates if this rule can be cloned in query builder
  - `cloudType` (required): Cloud Type associated with a detection rule
    - allOf:
      - `CloudType`
    - (): Cloud Type associated with a detection rule
  - `complianceStandards` (["array","null"]): The Compliance Standards for the rule
  - `controlIds` (["array","null"]): The Compliance Control Ids for the rule
  - `createdBy` (string): User name or identifier who initially created the detection rule
  - `createdOn` (integer int64): Attribute indicating when the detection rule is created
  - `criticalPaths` (object): Critical Paths
    - (any key: )
  - `description` (string, required): Conditional. Only required when creating a new detection rule
  - `enabled` (boolean, default `true`): This field specified if rule is active or disabled
  - `endTs` (integer int64): Attribute indicating if detection rule should be be disabled after a certain timestamp
  - `enhancedRemediation` (boolean): Indicates if enhanced remediation is available for a specific detection rule
  - `excluded` (boolean, default `false`): This field specified if rule is excluded from default policy
  - `findingCategories` (array of string): Finding Categories
  - `findingTypeId` (integer int32): Unique finding type id platform attribute related to xdm finding type
  - `findingTypes` (array of string): Finding Types
  - `id` (): Unique detection rule identifier
    - allOf:
      - `UUID`
    - (): Unique detection rule identifier
  - `labels` (["array","null"], maxItems 50, items maxLength 100): Conditional. Only required when creating a new detection rule
  - `lastModifiedBy` (string, required, minLength 1): This is unique identifier of the user who created/last updated the detection rule
  - `lastModifiedOn` (integer int64): Attribute indicating when the detection rule last created/modified
  - `module` (required): Conditional. Only required when creating a new detection rule
    - allOf:
      - `SupportedModule`
    - (): Conditional. Only required when creating a new detection rule
  - `name` (string, required): Conditional. Unique rule name, only required when creating a new detection rule
  - `query` (object, required): Conditional.This is the rule definition query described as an json object. The module can choose the parameters according to the use case. Only required when creating a new detection rule
    - (any key: )
  - `recommendation` (string): Steps/description for resolving the issue, usually it is detailed blob of text writeup
  - `remediation` (object): Actionable remediation steps to resolve the issue. Modules can decide the schema of the json object based on use case
    - (any key: )
  - `ruleExists` (boolean, default `false`): Indicates if a detection rule with same name already exists. Note: If true, rule will not be persisted.
  - `severity` (required): Conditional. It represents rules criticality and only required when creating a new detection rule
    - allOf:
      - `Severity`
    - (): Conditional. It represents rules criticality and only required when creating a new detection rule
  - `sourceId` (string): This is the unique identifier if provided and module needs to maintain it but an optional parameter, preferred format is module_name_<UUID> If source_id is not provided it will be kept empty
  - `startTs` (integer int64): Attribute indicating if detection rule should be be enabled at a certain timestamp
  - `subTypes` (array of `SubType`): Conditional. Only required when creating a new detection rule
  - `systemDefault` (boolean, default `false`): This specifies if the rule is out of box rule
  - `type` (required): Conditional. Only required when creating a new detection rule
    - allOf:
      - `RuleType`
    - (): Conditional. Only required when creating a new detection rule
  - `validateQuery` (boolean, default `false`): Indicates if a detection rule should only be validated for structure and semantics. Note: If true, rule will not be persisted.
- `RuleType` (string, enum: config, attack_path, network_reachability, identity, data, AI)
  - (string, enum: config, attack_path, network_reachability, identity, data, AI)
- `Severity` (string, enum: informational, low, medium, high, critical)
  - (string, enum: informational, low, medium, high, critical)
- `SubType` (string, enum: build, run, permissions)
  - (string, enum: build, run, permissions)
- `SupportedModule` (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)
  - (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)
- `UUID` (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)
  - (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)

## The EnumElement object

Schemas:
- `EnumElement` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)

## The EnumValue object

Schemas:
- `EnumValue` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)

## The ErrorDetail object

Schemas:
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)

## The FilterCriteria object

Schemas:
- `FilterCriteria` (object): Filter criteria supporting AND/OR logical operations and direct field searches
  - Filter criteria supporting AND/OR logical operations and direct field searches
  - `AND` (array of `FilterCriteria`): Array of filter criteria to be combined with AND logic
  - `OR` (array of `FilterCriteria`): Array of filter criteria to be combined with OR logic
  - `SEARCH_FIELD` (string): Field name to search on
  - `SEARCH_TYPE` (string): Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
  - `SEARCH_VALUE` (string): Value to search for

## The FilterData object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
- `FilterData` (object)
  - `filter` (object)
    - (any key: array of object)
  - `locked` (object)
    - (any key: array of object)
  - `paging` (object)
    - (any key: integer int32)
  - `sort` (array of object)
  - `userContext` (`UserContext`)
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
- `UserContext` (object)
  - `assetGroupIds` (array of integer int32)
  - `assetScope` (`AssetScope`)
  - `incidentDomains` (array of string)
  - `incidentScope` (`IncidentScope`)
  - `isAdmin` (boolean)
  - `sbacEnabled` (boolean)

## The FilterParams object

Schemas:
- `EnumValue` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `FilterParams` (object)
  - `ENUM_VALUES` (array of `EnumValue`)
  - `EXPAND_TREE_ON_SEARCH` (boolean)
  - `HIGHLIGHT_TYPEAHEAD` (boolean)
  - `IS_COUNTABLE` (boolean)
  - `WILDCARD_FILTERABLE` (boolean)

## The FindingDefinition object

Schemas:
- `FindingDefinition` (object)
  - `category` (string, required, minLength 1)
  - `docs` (string)
  - `name` (string, required, minLength 1)
  - `owner` (string, required, minLength 1)
  - `type_id` (integer int32, required)

## The HistogramFilterData object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
- `HistogramFilterData` (object)
  - `filter` (object)
    - (any key: array of object)
  - `userContext` (`UserContext`)
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
- `UserContext` (object)
  - `assetGroupIds` (array of integer int32)
  - `assetScope` (`AssetScope`)
  - `incidentDomains` (array of string)
  - `incidentScope` (`IncidentScope`)
  - `isAdmin` (boolean)
  - `sbacEnabled` (boolean)

## The IncidentScope object

Schemas:
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)

## The IssueRequest object

Schemas:
- `IssueRequest` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps

## The IssueRequest1 object

Schemas:
- `IssueRequest1` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps

## The IssueResponse object

Schemas:
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps

## The Metadata object

Schemas:
- `Metadata` (object): Metadata containing count information
  - Metadata containing count information
  - `filter_count` (integer int64, required): Number of rules matching the filter criteria
  - `total_count` (integer int64, required): Total number of rules available

## The Metadata1 object

Schemas:
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)

## The MetadataRequest object

Schemas:
- `IssueRequest` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `MetadataRequest` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest`
    - (): Issue information

## The MetadataRequest1 object

Schemas:
- `IssueRequest1` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `MetadataRequest1` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest1`
    - (): Issue information

## The MetadataResponse object

Schemas:
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps
- `MetadataResponse` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueResponse`
    - (): Issue information

## The PredefinedFilter object

Schemas:
- `PredefinedFilter` (object)
  - `filter` (object)
    - (any key: )
  - `sort` (array of `Sort`)
- `Sort` (object)
  - `FIELD` (string)
  - `ORDER` (string)

## The PublicRulesResponse object

Schemas:
- `ComplianceMetadata` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `Metadata` (object): Metadata containing count information
  - Metadata containing count information
  - `filter_count` (integer int64, required): Number of rules matching the filter criteria
  - `total_count` (integer int64, required): Total number of rules available
- `PublicRulesResponse` (object): Response containing a list of detection rules with metadata
  - Response containing a list of detection rules with metadata
  - `data` (array of `RuleData`, required): List of detection rules matching the filter criteria
  - `metadata` (required): Metadata about the response including counts
    - allOf:
      - `Metadata`
    - (): Metadata about the response including counts
- `RuleData` (object): Detection rule data
  - Detection rule data
  - `asset_types` (array of string): Array of asset type identifiers
  - `class` (string, required): Rule class
  - `compliance_metadata` (array of `ComplianceMetadata`): Array of compliance metadata objects with full standard and control information
  - `compliance_standards` (array of string): List of compliance standards associated with the rule
  - `created_by` (string, required): User who created the rule
  - `created_on` (integer int64, required): Timestamp when the rule was created (milliseconds since epoch)
  - `description` (string, required): Detailed description of the rule
  - `enabled` (boolean, required): Whether the rule is enabled
  - `id` (string, required): Unique identifier of the rule
  - `labels` (array of string): Custom labels associated with the rule
  - `last_modified_by` (string, required): User who last modified the rule
  - `last_modified_on` (integer int64, required): Timestamp when the rule was last modified (milliseconds since epoch)
  - `module` (string, required): Module the rule belongs to
  - `name` (string, required): Name of the rule
  - `provider` (string, required): Cloud provider
  - `severity` (string, required, enum: low, medium, high, critical, informational): Severity level of the rule
  - `system_default` (boolean, required): Whether this is a system default rule
  - `type` (string, required, enum: config, network, audit_event, anomaly, data): Type of the rule

## The QueryRequest object

Schemas:
- `QueryRequest` (object): Query object
  - Query object
  - `xql` (string, required, pattern `\S`): Valid XQL query string

## The QueryRequest1 object

Schemas:
- `QueryRequest1` (object): Query object
  - Query object
  - `xql` (string): XQL query string (only editable for custom config rules with XQL)

## The QueryResponse object

Schemas:
- `QueryResponse` (object): Query object
  - Query object
  - `xql` (string): XQL query string

## The RuleData object

Schemas:
- `ComplianceMetadata` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `RuleData` (object): Detection rule data
  - Detection rule data
  - `asset_types` (array of string): Array of asset type identifiers
  - `class` (string, required): Rule class
  - `compliance_metadata` (array of `ComplianceMetadata`): Array of compliance metadata objects with full standard and control information
  - `compliance_standards` (array of string): List of compliance standards associated with the rule
  - `created_by` (string, required): User who created the rule
  - `created_on` (integer int64, required): Timestamp when the rule was created (milliseconds since epoch)
  - `description` (string, required): Detailed description of the rule
  - `enabled` (boolean, required): Whether the rule is enabled
  - `id` (string, required): Unique identifier of the rule
  - `labels` (array of string): Custom labels associated with the rule
  - `last_modified_by` (string, required): User who last modified the rule
  - `last_modified_on` (integer int64, required): Timestamp when the rule was last modified (milliseconds since epoch)
  - `module` (string, required): Module the rule belongs to
  - `name` (string, required): Name of the rule
  - `provider` (string, required): Cloud provider
  - `severity` (string, required, enum: low, medium, high, critical, informational): Severity level of the rule
  - `system_default` (boolean, required): Whether this is a system default rule
  - `type` (string, required, enum: config, network, audit_event, anomaly, data): Type of the rule

## The RuleHistogramRequest object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
- `EnumElement` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `HistogramFilterData` (object)
  - `filter` (object)
    - (any key: array of object)
  - `userContext` (`UserContext`)
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
- `RuleHistogramRequest` (object)
  - `columns` (array of string)
  - `enums` (object)
    - (any key: array of `EnumElement`)
  - `filter_data` (`HistogramFilterData`)
  - `max_values_per_column` (integer int32)
  - `table_name` (string)
- `UserContext` (object)
  - `assetGroupIds` (array of integer int32)
  - `assetScope` (`AssetScope`)
  - `incidentDomains` (array of string)
  - `incidentScope` (`IncidentScope`)
  - `isAdmin` (boolean)
  - `sbacEnabled` (boolean)

## The RuleMigrationErrorLogRequest object

Schemas:
- `RuleMigrationErrorLogRequest` (object)
  - `item_type` (string)

## The RuleMigrationRequest object

Schemas:
- `RuleMigrationRequest` (object)
  - `item_type` (`UserSelectedOperation`)
  - `migration_ts` (integer int64)
  - `user_selected_operations` (array of `UserSelectedOperation`, required, minItems 1)
- `UserSelectedOperation` (string, enum: cloudsec-rules, cloudsec-compliance-standards, cloudsec-policies, cloudsec-notifications)
  - (string, enum: cloudsec-rules, cloudsec-compliance-standards, cloudsec-policies, cloudsec-notifications)

## The RuleMigrationStatusRequest object

Schemas:
- `RuleMigrationStatusRequest` (object)
  - `activation_time` (integer int64)
  - `item_type` (string)

## The RuleResponse object

Schemas:
- `ComplianceMetadata1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
  - `control_name` (string): Full name of the compliance control
  - `standard_name` (string): Full name of the compliance standard
- `IssueResponse` (object): Issue information
  - Issue information
  - `recommendation` (string): Remediation steps
- `MetadataResponse` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueResponse`
    - (): Issue information
- `QueryResponse` (object): Query object
  - Query object
  - `xql` (string): XQL query string
- `RuleResponse` (object): Response for rule operations
  - Response for rule operations
  - `asset_types` (array of string): Array of asset type identifiers
  - `compliance_metadata` (array of `ComplianceMetadata1`): Array of compliance metadata objects with full standard and control information
  - `created_by` (string): Creator identifier
  - `created_on` (integer int64): Creation timestamp (epoch milliseconds)
  - `deleted` (boolean): Deletion status
  - `deleted_at` (integer int64): Deletion timestamp (epoch milliseconds)
  - `deleted_by` (string): User who deleted the rule
  - `description` (string): Rule description
  - `enabled` (boolean): Rule enabled status
  - `id` (string): Unique rule identifier
  - `labels` (array of string): Custom labels
  - `last_modified_by` (string): Last modifier
  - `last_modified_on` (integer int64): Last modification timestamp (epoch milliseconds)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataResponse`
    - (): Metadata containing issue information
  - `name` (string): Rule name
  - `providers` (array of string): Cloud providers (derived from asset_types)
  - `query` (): Query object
    - allOf:
      - `QueryResponse`
    - (): Query object
  - `rule_class` (string): Rule class
  - `severity` (string): Rule severity
  - `system_default` (boolean): System default rule indicator
  - `type` (string): Rule type

## The RuleType object

Schemas:
- `RuleType` (string, enum: config, attack_path, network_reachability, identity, data, AI)
  - (string, enum: config, attack_path, network_reachability, identity, data, AI)

## The RulesDataRequest object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
- `FilterData` (object)
  - `filter` (object)
    - (any key: array of object)
  - `locked` (object)
    - (any key: array of object)
  - `paging` (object)
    - (any key: integer int32)
  - `sort` (array of object)
  - `userContext` (`UserContext`)
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
- `RulesDataRequest` (object)
  - `extraData` (string)
  - `filter_data` (`FilterData`)
  - `jsons` (array of string)
- `UserContext` (object)
  - `assetGroupIds` (array of integer int32)
  - `assetScope` (`AssetScope`)
  - `incidentDomains` (array of string)
  - `incidentScope` (`IncidentScope`)
  - `isAdmin` (boolean)
  - `sbacEnabled` (boolean)

## The RulesPublicDataRequest object

[only XDR]

Schemas:
- `FilterCriteria` (object): Filter criteria supporting AND/OR logical operations and direct field searches
  - Filter criteria supporting AND/OR logical operations and direct field searches
  - `AND` (array of `FilterCriteria`): Array of filter criteria to be combined with AND logic
  - `OR` (array of `FilterCriteria`): Array of filter criteria to be combined with OR logic
  - `SEARCH_FIELD` (string): Field name to search on
  - `SEARCH_TYPE` (string): Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
  - `SEARCH_VALUE` (string): Value to search for
- `RulesPublicDataRequest` (object): Request body for querying detection rules
  - Request body for querying detection rules
  - `filter` (): Filter criteria for searching rules
    - allOf:
      - `FilterCriteria`
    - (): Filter criteria for searching rules
  - `search_from` (integer int32): Offset index for pagination
  - `search_to` (integer int32): Ending index for pagination. The default is 100, and it can be up to 1000.For example, when `search_from` is `10` and `search_to` is `100`, the API retrieves results from index `10` through `100`
  - `sort` (array of `SortCriteria`): Sort criteria
- `SortCriteria` (object)
  - `FIELD` (string, required, pattern `\S`): Field name to sort by
  - `ORDER` (string): Sort order (ASC or DESC)

[/only]

[only CLOUD]

Schemas:
- `FilterCriteria` (object): Filter criteria supporting AND/OR logical operations and direct field searches
  - Filter criteria supporting AND/OR logical operations and direct field searches
  - `AND` (array of `FilterCriteria`): Array of filter criteria to be combined with AND logic
  - `OR` (array of `FilterCriteria`): Array of filter criteria to be combined with OR logic
  - `SEARCH_FIELD` (string): Field name to search on
  - `SEARCH_TYPE` (string): Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
  - `SEARCH_VALUE` (string): Value to search for
- `RulesPublicDataRequest` (object): Request body for querying detection rules
  - Request body for querying detection rules
  - `filter` (): Filter criteria for searching rules
    - allOf:
      - `FilterCriteria`
    - (): Filter criteria for searching rules
  - `search_from` (integer int32): Offset index for pagination
  - `search_to` (integer int32, maximum 1000, default `100`): Ending index for pagination. The default is 100, and it can be up to 1000. For example, when `search_from` is `10` and `search_to` is `100`, the API retrieves results from index `10` through `100`.
  - `sort` (array of `SortCriteria`): Sort criteria
- `SortCriteria` (object)
  - `FIELD` (string, required, pattern `\S`): Field name to sort by
  - `ORDER` (string): Sort order (ASC or DESC)

[/only]

## The Severity object

Schemas:
- `Severity` (string, enum: informational, low, medium, high, critical)
  - (string, enum: informational, low, medium, high, critical)

## The Sort object

Schemas:
- `Sort` (object)
  - `FIELD` (string)
  - `ORDER` (string)

## The SortCriteria object

Schemas:
- `SortCriteria` (object)
  - `FIELD` (string, required, pattern `\S`): Field name to sort by
  - `ORDER` (string): Sort order (ASC or DESC)

## The SubType object

Schemas:
- `SubType` (string, enum: build, run, permissions)
  - (string, enum: build, run, permissions)

## The SupportedModule object

Schemas:
- `SupportedModule` (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)
  - (string, enum: PLATFORM, CWP, CNAPP, CIEM, DSPM, API_SECURITY, CAS, CSPM, ASM, ITDR, CNS, ORPHAN, AISPM)

## The TableViewDefinition object

Schemas:
- `ColumnDefinition` (object)
  - `ALLOWED_FILTERS` (array of object)
  - `AUTOCOMPLETE_SUPPORTED` (boolean)
  - `COLUMN_TYPE` (string)
  - `DATA_TYPE` (string)
  - `DISABLE_TRANSLATE_ENUM` (boolean)
  - `ENABLES_COLUMNS` (object)
    - (any key: )
  - `EXTRA_FIELDS` (array of object)
  - `FIELD_NAME` (string)
  - `FIELD_PRETTY_NAME` (string)
  - `FIELD_TITLE` (object)
    - (any key: )
  - `FILTERABLE` (boolean)
  - `FILTER_PARAMS` (`FilterParams`)
  - `HIGHLIGHT` (object)
    - (any key: )
  - `HISTOGRAM_SUPPORTED` (boolean)
  - `IS_HIDDEN` (boolean)
  - `IS_JSON_VALUE` (boolean)
  - `IS_MULTI_VALUE` (boolean)
  - `ORDER_POSITION` (integer int32)
  - `SORTABLE` (boolean)
  - `STACKING_VIEW_DEF` (object)
    - (any key: )
  - `TOOLTIP` (object)
    - (any key: )
- `EnumValue` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `FilterParams` (object)
  - `ENUM_VALUES` (array of `EnumValue`)
  - `EXPAND_TREE_ON_SEARCH` (boolean)
  - `HIGHLIGHT_TYPEAHEAD` (boolean)
  - `IS_COUNTABLE` (boolean)
  - `WILDCARD_FILTERABLE` (boolean)
- `PredefinedFilter` (object)
  - `filter` (object)
    - (any key: )
  - `sort` (array of `Sort`)
- `Sort` (object)
  - `FIELD` (string)
  - `ORDER` (string)
- `TableViewDefinition` (object)
  - `AGGREGATED_COLUMN_DATA` (object)
    - (any key: )
  - `COLUMN_DEFINITIONS` (array of `ColumnDefinition`)
  - `DATASET_ID` (string)
  - `DATA_ID` (string)
  - `DATA_TYPE` (string)
  - `DEFAULT_COLUMN_USED` (boolean)
  - `ENTITY_TYPE` (string)
  - `EXPORT_METHODS` (array of object)
  - `KEY_COLUMN` (string)
  - `PREDEFINED_FILTER` (`PredefinedFilter`)
  - `TABLE_CONFIGURATION` (object)
    - (any key: )
  - `TABLE_DESCRIPTION` (string)
  - `TABLE_NAME` (string)
  - `TIME_FIELD` (string)
  - `TOTAL_WIDGETS` (integer int32)
  - `VIEW_DATA` (object)
    - (any key: )

## The UUID object

Schemas:
- `UUID` (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)
  - (string uuid, pattern `[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}`)

## The UnifiedQueryDefinition object

Schemas:
- `UnifiedQueryDefinition` (object)
  - `json` (object)
    - (any key: )
  - `xql` (string)

## The UnifiedRuleSeverity object

Schemas:
- `UnifiedRuleSeverity` (string, enum: INFORMATIONAL, LOW, MEDIUM, HIGH, CRITICAL)
  - (string, enum: INFORMATIONAL, LOW, MEDIUM, HIGH, CRITICAL)

## The UnifiedRuleType object

Schemas:
- `UnifiedRuleType` (string, enum: SILENT, DETECTION, FINDING)
  - (string, enum: SILENT, DETECTION, FINDING)

## The UpdateRuleRequest object

Schemas:
- `ComplianceMetadataRequest1` (object): Compliance metadata object
  - Compliance metadata object
  - `control_id` (string): Compliance control identifier
- `IssueRequest1` (object): Issue information
  - Issue information
  - `recommendation` (string, maxLength 5000): Remediation steps
- `MetadataRequest1` (object): Metadata object
  - Metadata object
  - `issue` (): Issue information
    - allOf:
      - `IssueRequest1`
    - (): Issue information
- `QueryRequest1` (object): Query object
  - Query object
  - `xql` (string): XQL query string (only editable for custom config rules with XQL)
- `UpdateRuleRequest` (object): Request body for updating a detection rule
  - Request body for updating a detection rule
  - `asset_types` (array of string, minItems 1, maxItems 1): Array with single asset type identifier (exactly one if provided)
  - `compliance_metadata` (array of `ComplianceMetadataRequest1`, maxItems 100): List of compliance metadata with control IDs
  - `description` (string, maxLength 2000): Rule description
  - `enabled` (boolean): Rule enabled status
  - `labels` (array of string, maxItems 50, items maxLength 100): Custom labels (max 50, each max 100 chars)
  - `metadata` (): Metadata containing issue information
    - allOf:
      - `MetadataRequest1`
    - (): Metadata containing issue information
  - `name` (string, maxLength 255): Rule name (must be unique if changed)
  - `query` (): Query object containing XQL (only editable for custom config rules with XQL)
    - allOf:
      - `QueryRequest1`
    - (): Query object containing XQL (only editable for custom config rules with XQL)
  - `rule_class` (string, required): Rule class - Must be 'config' (CSPM)
  - `severity` (string): Rule severity (low, medium, high, critical, informational)
  - `type` (string): Rule type - Must be 'DETECTION'

## The UserContext object

Schemas:
- `AssetScope` (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
  - (string, enum: NO_ASSETS, ALL_ASSETS, ASSET_GROUPS)
- `IncidentScope` (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
  - (string, enum: NO_INCIDENT, ALL_INCIDENT, INCIDENT_GROUPS)
- `UserContext` (object)
  - `assetGroupIds` (array of integer int32)
  - `assetScope` (`AssetScope`)
  - `incidentDomains` (array of string)
  - `incidentScope` (`IncidentScope`)
  - `isAdmin` (boolean)
  - `sbacEnabled` (boolean)

## The UserSelectedOperation object

Schemas:
- `UserSelectedOperation` (string, enum: cloudsec-rules, cloudsec-compliance-standards, cloudsec-policies, cloudsec-notifications)
  - (string, enum: cloudsec-rules, cloudsec-compliance-standards, cloudsec-policies, cloudsec-notifications)

## The ValidationErrorResponse object

Schemas:
- `ErrorDetail` (object)
  - `field` (string)
  - `message` (string)
- `Metadata1` (object)
  - `err_extra` (array of `ErrorDetail`)
- `ValidationErrorResponse` (object)
  - `err_msg` (string)
  - `metadata` (`Metadata1`)
