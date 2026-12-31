# Indicator field structure
> Learn about the default fields for extended threat intelligence (XTI) indicators.
Applies to: XSIAM XDR CLOUD-RT
Other versions: AGENTIX `../../../extended-threat-intelligence/xti-indicators/indicator-field-structure.md`; AGENTIX `../../../threat-intel-management/indicator-configuration/customize-indicator-fields-and-types/create-an-indicator-field/indicator-field-structure.md`; XSIAM `../../threat-intel-management/indicator-configuration/customize-indicator-fields-and-types/create-an-indicator-field/indicator-field-structure.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/indicator-field-structure, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/indicator-field-structure, cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/xti-indicators/indicator-field-structure

XTI indicator default fields are system fields created and managed by Cortex. These fields are displayed on the Indicators page and in indicator overview and details for all the indicator types that they are applicable to. Third party indicator fields are mapped to these default fields whenever possible. Any third-party indicator field that is not mapped to a default field is considered a custom field. This documentation describes the XTI indicator default fields.

XTI indicators are STIX Cyber-observable Objects (SCOs) based on the STIX 2.1 specifications. XTI supports the following indicator types:

* **Domain**: Represents a network domain name, similar to the STIX Domain Name object.
* **File hash**: Represents a single file hash using the SHA-256 algorithm.
* **IP address**: Represents an IPv4 address.
* **URL**: Represents a Uniform Resource Locator (URL).

The following table describes the fields available for all available indicator types.

* The **Field** column provides the name of the field displayed on the user interface.
* The **Indicator type** column indicates whether the field is available for all indicator types or for a specific indicator type only.
* The **XQL attribute** column matches the field to the corresponding attribute in the threat\_intel\_indicators XQL dataset.

[only XSIAM]

| Field | Indicator type | Description | Example value | Data type | XQL attribute |
|---|---|---|---|---|---|
| Field | **Indicator type** | **Description** | **Example value** | **Data type** | **XQL value** |
| Value | All | The specific IP address, domain name, URL, or hash value | wemobiledauk.com | Text | _value_ |
| ID | All | The unique identifier for the object in the STIX format (e.g., account--&#x3C;UUID>, indicator--&#x3C;UUID>, or malware--&#x3C;UUID>) | domain-name--91711f57-ec67-5bfc-af8b-fbaba4c9bb52 | Text | _id_ |
| Type | All | The indicator type: Domain, File Hash, IP, or URL | Domain | Enumeration | _type_ |
| Verdict | All | The classification of the indicator, which can be Malicious, Suspicious, Benign, or Unknown | Malicious | Enumeration | _verdict_ |
| Verdict Categories | All | The internal sources and category values that contribute to an indicator's overall verdict. | DNS: allowlist | JSON | _verdict_categories_ |
| Custom Fields | All | Custom fields that are not mapped to default fields. | – | JSON | _custom_fields_ |
| Description | All | A detailed definition of the object on Cortex. | Banking trojan and malware loader | Text | _description_ |
| First Seen | All | The timestamp indicating when the indicator was first observed in the environment | Jan 10th 2026 08:00:00 | Timestamp | _first_seen_ |
| Last Seen | All | The timestamp indicating the most recent time the indicator was observed | Mar 15th 2026 12:30:00 | Timestamp | _last_seen_ |
| Created at | All | The timestamp for when the indicator record was created in the system | Feb 5th 2026 20:12:44 | Timestamp | _created_ |
| Last Updated | All | The timestamp for the most recent modification to the indicator's metadata or status | May 19th 2026 18:00:00 | Timestamp | _last_updated_ |
| Expiration Status | All | The current status of the indicator's lifecycle (e.g., Active or Expired). Its value is derived at read time from the Expired on timestamp. | Active | Enumeration | _expiration_status_ |
| Created by User | All | The name or email of the specific user who manually created or imported the indicator | Alice Jones | Text | _created_by_user_ |
| Created by Source Brand | All | The name of the vendor or source brand (e.g., Unit 42, VirusTotal) that initially provided the indicator | Unit42 | Text | _created_by_source_brand_ |
| Created by Source Instance | All | The specific instance of an integration that first ingested the indicator | unit42-instance-1 | Text | _created_by_source_instance_ |
| Creation Method | All | The method used to ingest the indicator into the system (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment) | Ingestion | Enumeration | _creation_method_ |
| Last Updated by User | All | The name or email of the specific user who performed the most recent manual update (e.g., a verdict override). | Alice Jones | Text | _last_updated_by_user_ |
| Last Updated by Source Brand | All | The vendor or source brand that provided the data for the most recent automatic update | Unit42 | Text | _last_updated_by_source_brand_ |
| Last Updated by Source Instance | All | The specific integration instance that performed the most recent update | unit42-instance-1 | Text | _last_updated_by_source_instance_ |
| Last Update Method | All | The method by which the indicator was last modified (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment). | User | Enumeration | _last_modification_method_ |
| Updated by Source Brands | All | A cumulative list of all source brands that have contributed updates to this indicator | Unit42, User | Array | _updated_by_source_brands_ |
| Updated by Source Instances | All | A cumulative list of all integration instances that have contributed updates to this indicator | unit42-instance-1, af-instance-2 | Array | _updated_by_source_instances_ |
| Sources | All | A list of sources that have provided data for this indicator. | Unit42, User | Array | – |
| Tags | All | Metadata labels attached to the object, often used for categorization and filtering during investigations | apt, false-positive | Array | _tags_ |
| Blocked | All | A Boolean switch (true/false) used to mark the object as blocked within the user's specific environment | True | Enum | _blocked_ |
| Community Notes | All | A field for comments and free-form notes regarding the indicator, allowing for collaborative context or historical observations | Confirmed C2 domain | JSON | _community_notes_ |
| Traffic Light Protocol | All | A set of designations (Red, Amber, Green, or Clear/White) used to ensure that sensitive information is shared with the appropriate audience | Green | Enumeration | _tlp_ |
| SHA1 | File | The SHA1 hash | da39a3ee5e6b4b0d3255bfef95601890afd80709 | Text | _file_attributes.sha1_ |
| MD5 | File | The MD5 hash | d41d8cd98f00b204e9800998ecf8427e | Text | _file_attributes.md5_ |
| SHA512 | File | The SHA512 hash | cf83e1357eefb8bdf1542850d66d8007d620e405... | Text | _file_attributes.sha512_ |
| SSDeep | File | The SSDeep hash | 3:AXGBicFlgVNhBGCb4G7:AXGBiFNhxkv | Text | _file_attributes.ssdeep_ |
| Imphash | File | The imphash | f34d5f2d4577ed6d9ceec516c1f5a744 | Text | _file_attributes.imphash_ |
| File Type | File | The type of the file | PE32 executable | Text | _file_attributes.file_type_ |
| File Size | File | The file size | 245760 | Integer | _file_attributes.file_size_ |
| File Extension | File | The file extension | .exe | Text | _file_attributes.file_extension_ |
| Associated File Names | File | Names the file is associated with | malware.exe, payload.dll | Array | _file_attributes.associated_file_names_ |
| File Creation Date | File | The file creation date | Jan 15th 2026 10:30:00 | Timestamp | _file_attributes.file_creation_date_ |
| File Path | File | The path to the file | C:\Users\Admin\Downloads\malware.exe | Text | _file_attributes.file_path_ |
| Quarantined | File | Indicates if the file was quarantined (True or False) | True | Enumeration | _file_attributes.quarantined_ |
| DNS Records | Domain | All types of DNS records with a timestamp and their values (GRID) | Type: A | JSON | _dns_ |
| Certificates | Domain, URL | Any certificates issued for the domain | Let's Encrypt: 01:AB:CD | JSON | _certificates_ |
| WHOIS Records | Domain, IP | Any records from WHOIS about the domain (GRID) | Name Servers: udns1.csudns.com | JSON | _whois_ |
| Geo Country | IP | The country where the object is located | United States | Text | _geo.country_ |
| Geo Region | IP | The region where the object is located | United States | Text | _geo.location_ |

[/only]

[only XDR CLOUD-RT]

| Field | Indicator type | Description | Example value | Data type | XQL attribute |
|---|---|---|---|---|---|
| **Field** | **Indicator type** | **Description** | **Example value** | **Data type** | **XQL attribute** |
| Value | All | The specific IP address, domain name, URL, or hash value | wemobiledauk.com | Text | _value_ |
| ID | All | The unique identifier for the object in the STIX format (e.g., account--&#x3C;UUID>, indicator--&#x3C;UUID>, or malware--&#x3C;UUID>) | domain-name--91711f57-ec67-5bfc-af8b-fbaba4c9bb52 | Text | _id_ |
| Type | All | The indicator type: Domain, File Hash, IP, or URL | Domain | Enumeration | _type_ |
| Verdict | All | The classification of the indicator, which can be Malicious, Suspicious, Benign, or Unknown | Malicious | Enumeration | _verdict_ |
| Verdict Categories | All | The internal sources and category values that contribute to an indicator's overall verdict. | DNS: allowlist | JSON | _verdict_categories_ |
| Custom Fields | All | Custom fields that are not mapped to default fields. | – | JSON | _custom_fields_ |
| Description | All | A detailed definition of the object on Cortex. | Banking trojan and malware loader | Text | _description_ |
| First Seen | All | The timestamp indicating when the indicator was first observed in the environment | Jan 10th 2026 08:00:00 | Timestamp | _first_seen_ |
| Last Seen | All | The timestamp indicating the most recent time the indicator was observed | Mar 15th 2026 12:30:00 | Timestamp | _last_seen_ |
| Created at | All | The timestamp for when the indicator record was created in the system | Feb 5th 2026 20:12:44 | Timestamp | _created_ |
| Last Updated | All | The timestamp for the most recent modification to the indicator's metadata or status | May 19th 2026 18:00:00 | Timestamp | _last_updated_ |
| Expiration Status | All | The current status of the indicator's lifecycle (e.g., Active or Expired). Its value is derived at read time from the Expired on timestamp. | Active | Enumeration | _expiration_status_ |
| Created by User | All | The name or email of the specific user who manually created or imported the indicator | Alice Jones | Text | _created_by_user_ |
| Created by Source Brand | All | The name of the vendor or source brand (e.g., Unit 42, VirusTotal) that initially provided the indicator | Unit42 | Text | _created_by_source_brand_ |
| Created by Source Instance | All | The specific instance of an integration that first ingested the indicator | unit42-instance-1 | Text | _created_by_source_instance_ |
| Creation Method | All | The method used to ingest the indicator into the system (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment) | Ingestion | Enumeration | _creation_method_ |
| Last Updated by User | All | The name or email of the specific user who performed the most recent manual update (e.g., a verdict override). | Alice Jones | Text | _last_updated_by_user_ |
| Last Updated by Source Brand | All | The vendor or source brand that provided the data for the most recent automatic update | Unit42 | Text | _last_updated_by_source_brand_ |
| Last Updated by Source Instance | All | The specific integration instance that performed the most recent update | unit42-instance-1 | Text | _last_updated_by_source_instance_ |
| Last Update Method | All | The method by which the indicator was last modified (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment). | User | Enumeration | _last_modification_method_ |
| Updated by Source Brands | All | A cumulative list of all source brands that have contributed updates to this indicator | Unit42, User | Array | _updated_by_source_brands_ |
| Updated by Source Instances | All | A cumulative list of all integration instances that have contributed updates to this indicator | unit42-instance-1, af-instance-2 | Array | _updated_by_source_instances_ |
| Sources | All | A list of sources that have provided data for this indicator. | Unit42, User | Array | – |
| Tags | All | Metadata labels attached to the object, often used for categorization and filtering during investigations | apt, false-positive | Array | _tags_ |
| Blocked | All | A Boolean switch (true/false) used to mark the object as blocked within the user's specific environment | True | Enum | _blocked_ |
| Community Notes | All | A field for comments and free-form notes regarding the indicator, allowing for collaborative context or historical observations | Confirmed C2 domain | JSON | _community_notes_ |
| Traffic Light Protocol | All | A set of designations (Red, Amber, Green, or Clear/White) used to ensure that sensitive information is shared with the appropriate audience | Green | Enumeration | _tlp_ |
| SHA1 | File | The SHA1 hash | da39a3ee5e6b4b0d3255bfef95601890afd80709 | Text | _file_attributes.sha1_ |
| MD5 | File | The MD5 hash | d41d8cd98f00b204e9800998ecf8427e | Text | _file_attributes.md5_ |
| SHA512 | File | The SHA512 hash | cf83e1357eefb8bdf1542850d66d8007d620e405... | Text | _file_attributes.sha512_ |
| SSDeep | File | The SSDeep hash | 3:AXGBicFlgVNhBGCb4G7:AXGBiFNhxkv | Text | _file_attributes.ssdeep_ |
| Imphash | File | The imphash | f34d5f2d4577ed6d9ceec516c1f5a744 | Text | _file_attributes.imphash_ |
| File Type | File | The type of the file | PE32 executable | Text | _file_attributes.file_type_ |
| File Size | File | The file size | 245760 | Integer | _file_attributes.file_size_ |
| File Extension | File | The file extension | .exe | Text | _file_attributes.file_extension_ |
| Associated File Names | File | Names the file is associated with | malware.exe, payload.dll | Array | _file_attributes.associated_file_names_ |
| File Creation Date | File | The file creation date | Jan 15th 2026 10:30:00 | Timestamp | _file_attributes.file_creation_date_ |
| File Path | File | The path to the file | C:\Users\Admin\Downloads\malware.exe | Text | _file_attributes.file_path_ |
| Quarantined | File | Indicates if the file was quarantined (True or False) | True | Enumeration | _file_attributes.quarantined_ |
| DNS Records | Domain | All types of DNS records with a timestamp and their values (GRID) | Type: A | JSON | _dns_ |
| Certificates | Domain, URL | Any certificates issued for the domain | Let's Encrypt: 01:AB:CD | JSON | _certificates_ |
| WHOIS Records | Domain, IP | Any records from WHOIS about the domain (GRID) | Name Servers: udns1.csudns.com | JSON | _whois_ |
| Geo Country | IP | The country where the object is located | United States | Text | _geo.country_ |
| Geo Region | IP | The region where the object is located | United States | Text | _geo.location_ |

[/only]
