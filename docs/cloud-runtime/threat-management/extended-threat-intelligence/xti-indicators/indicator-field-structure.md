# Indicator field structure

Path: Cortex Cloud Runtime Security > Threat Management > Extended Threat Intelligence > XTI indicators > Indicator field structure
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/xti-indicators/indicator-field-structure
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/indicator-field-structure
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn about the default fields for extended threat intelligence (XTI) indicators.

XTI indicator default fields are system fields created and managed by Cortex. These fields are displayed on the Indicators page and in indicator overview and details for all the indicator types that they are applicable to. Third party indicator fields are mapped to these default fields whenever possible. Any third-party indicator field that is not mapped to a default field is considered a custom field. This documentation describes the XTI indicator default fields.

XTI indicators are STIX Cyber-observable Objects (SCOs) based on the STIX 2.1 specifications. XTI supports the following indicator types:

* **Domain**: Represents a network domain name, similar to the STIX Domain Name object.
* **File hash**: Represents a single file hash using the SHA-256 algorithm.
* **IP address**: Represents an IPv4 address.
* **URL**: Represents a Uniform Resource Locator (URL).

The following table describes the fields available for all available indicator types.

* The **Field** column provides the name of the field displayed on the user interface.
* The **Indicator type** column indicates whether the field is available for all indicator types or for a specific indicator type only.
* The **XQL attribute** column matches the field to the corresponding attribute in the threat_intel_indicators XQL dataset.
*

****Field****
- Indicator type: **Indicator type**
- Description: **Description**
- Example value: **Example value**
- Data type: **Data type**
- XQL attribute: **XQL attribute**

**Value**
- Indicator type: All
- Description: The specific IP address, domain name, URL, or hash value
- Example value: wemobiledauk.com
- Data type: Text
- XQL attribute: *value*

**ID**
- Indicator type: All
- Description: The unique identifier for the object in the STIX format (e.g., account--<uuid>, indicator--<uuid>, or malware--<uuid>)</uuid></uuid></uuid>
- Example value: domain-name--91711f57-ec67-5bfc-af8b-fbaba4c9bb52
- Data type: Text
- XQL attribute: *id*

**Type**
- Indicator type: All
- Description: The indicator type: Domain, File Hash, IP, or URL
- Example value: Domain
- Data type: Enumeration
- XQL attribute: *type*

**Verdict**
- Indicator type: All
- Description: The classification of the indicator, which can be Malicious, Suspicious, Benign, or Unknown
- Example value: Malicious
- Data type: Enumeration
- XQL attribute: *verdict*

**Verdict Categories**
- Indicator type: All
- Description: The internal sources and category values that contribute to an indicator's overall verdict.
- Example value: DNS: allowlist
- Data type: JSON
- XQL attribute: *verdict_categories*

**Custom Fields**
- Indicator type: All
- Description: Custom fields that are not mapped to default fields.
- Example value: –
- Data type: JSON
- XQL attribute: *custom_fields*

**Description**
- Indicator type: All
- Description: A detailed definition of the object on Cortex.
- Example value: Banking trojan and malware loader
- Data type: Text
- XQL attribute: *description*

**First Seen**
- Indicator type: All
- Description: The timestamp indicating when the indicator was first observed in the environment
- Example value: Jan 10th 2026 08:00:00
- Data type: Timestamp
- XQL attribute: *first_seen*

**Last Seen**
- Indicator type: All
- Description: The timestamp indicating the most recent time the indicator was observed
- Example value: Mar 15th 2026 12:30:00
- Data type: Timestamp
- XQL attribute: *last_seen*

**Created at**
- Indicator type: All
- Description: The timestamp for when the indicator record was created in the system
- Example value: Feb 5th 2026 20:12:44
- Data type: Timestamp
- XQL attribute: *created*

**Last Updated**
- Indicator type: All
- Description: The timestamp for the most recent modification to the indicator's metadata or status
- Example value: May 19th 2026 18:00:00
- Data type: Timestamp
- XQL attribute: *last_updated*

**Expiration Status**
- Indicator type: All
- Description: The current status of the indicator's lifecycle (e.g., Active or Expired). Its value is derived at read time from the Expired on timestamp.
- Example value: Active
- Data type: Enumeration
- XQL attribute: *expiration_status*

**Created by User**
- Indicator type: All
- Description: The name or email of the specific user who manually created or imported the indicator
- Example value: Alice Jones
- Data type: Text
- XQL attribute: *created_by_user*

**Created by Source Brand**
- Indicator type: All
- Description: The name of the vendor or source brand (e.g., Unit 42, VirusTotal) that initially provided the indicator
- Example value: Unit42
- Data type: Text
- XQL attribute: *created_by_source_brand*

**Created by Source Instance**
- Indicator type: All
- Description: The specific instance of an integration that first ingested the indicator
- Example value: unit42-instance-1
- Data type: Text
- XQL attribute: *created_by_source_instance*

**Creation Method**
- Indicator type: All
- Description: The method used to ingest the indicator into the system (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment)
- Example value: Ingestion
- Data type: Enumeration
- XQL attribute: *creation_method*

**Last Updated by User**
- Indicator type: All
- Description: The name or email of the specific user who performed the most recent manual update (e.g., a verdict override).
- Example value: Alice Jones
- Data type: Text
- XQL attribute: *last_updated_by_user*

**Last Updated by Source Brand**
- Indicator type: All
- Description: The vendor or source brand that provided the data for the most recent automatic update
- Example value: Unit42
- Data type: Text
- XQL attribute: *last_updated_by_source_brand*

**Last Updated by Source Instance**
- Indicator type: All
- Description: The specific integration instance that performed the most recent update
- Example value: unit42-instance-1
- Data type: Text
- XQL attribute: *last_updated_by_source_instance*

**Last Update Method**
- Indicator type: All
- Description: The method by which the indicator was last modified (Ingestion, User, Enrichment, Automation, Third Party Feed, or Third Party Enrichment).
- Example value: User
- Data type: Enumeration
- XQL attribute: *last_modification_method*

**Updated by Source Brands**
- Indicator type: All
- Description: A cumulative list of all source brands that have contributed updates to this indicator
- Example value: Unit42, User
- Data type: Array
- XQL attribute: *updated_by_source_brands*

**Updated by Source Instances**
- Indicator type: All
- Description: A cumulative list of all integration instances that have contributed updates to this indicator
- Example value: unit42-instance-1, af-instance-2
- Data type: Array
- XQL attribute: *updated_by_source_instances*

**Sources**
- Indicator type: All
- Description: A list of sources that have provided data for this indicator.
- Example value: Unit42, User
- Data type: Array
- XQL attribute: –

**Tags**
- Indicator type: All
- Description: Metadata labels attached to the object, often used for categorization and filtering during investigations
- Example value: apt, false-positive
- Data type: Array
- XQL attribute: *tags*

**Blocked**
- Indicator type: All
- Description: A Boolean switch (true/false) used to mark the object as blocked within the user's specific environment
- Example value: True
- Data type: Enum
- XQL attribute: *blocked*

**Community Notes**
- Indicator type: All
- Description: A field for comments and free-form notes regarding the indicator, allowing for collaborative context or historical observations
- Example value: Confirmed C2 domain
- Data type: JSON
- XQL attribute: *community_notes*

**Traffic Light Protocol**
- Indicator type: All
- Description: A set of designations (Red, Amber, Green, or Clear/White) used to ensure that sensitive information is shared with the appropriate audience
- Example value: Green
- Data type: Enumeration
- XQL attribute: *tlp*

**SHA1**
- Indicator type: File
- Description: The SHA1 hash
- Example value: da39a3ee5e6b4b0d3255bfef95601890afd80709
- Data type: Text
- XQL attribute: *file_attributes.sha1*

**MD5**
- Indicator type: File
- Description: The MD5 hash
- Example value: d41d8cd98f00b204e9800998ecf8427e
- Data type: Text
- XQL attribute: *file_attributes.md5*

**SHA512**
- Indicator type: File
- Description: The SHA512 hash
- Example value: cf83e1357eefb8bdf1542850d66d8007d620e405...
- Data type: Text
- XQL attribute: *file_attributes.sha512*

**SSDeep**
- Indicator type: File
- Description: The SSDeep hash
- Example value: 3:AXGBicFlgVNhBGCb4G7:AXGBiFNhxkv
- Data type: Text
- XQL attribute: *file_attributes.ssdeep*

**Imphash**
- Indicator type: File
- Description: The imphash
- Example value: f34d5f2d4577ed6d9ceec516c1f5a744
- Data type: Text
- XQL attribute: *file_attributes.imphash*

**File Type**
- Indicator type: File
- Description: The type of the file
- Example value: PE32 executable
- Data type: Text
- XQL attribute: *file_attributes.file_type*

**File Size**
- Indicator type: File
- Description: The file size
- Example value: 245760
- Data type: Integer
- XQL attribute: *file_attributes.file_size*

**File Extension**
- Indicator type: File
- Description: The file extension
- Example value: .exe
- Data type: Text
- XQL attribute: *file_attributes.file_extension*

**Associated File Names**
- Indicator type: File
- Description: Names the file is associated with
- Example value: malware.exe, payload.dll
- Data type: Array
- XQL attribute: *file_attributes.associated_file_names*

**File Creation Date**
- Indicator type: File
- Description: The file creation date
- Example value: Jan 15th 2026 10:30:00
- Data type: Timestamp
- XQL attribute: *file_attributes.file_creation_date*

**File Path**
- Indicator type: File
- Description: The path to the file
- Example value: C:\Users\Admin\Downloads\malware.exe
- Data type: Text
- XQL attribute: *file_attributes.file_path*

**Quarantined**
- Indicator type: File
- Description: Indicates if the file was quarantined (True or False)
- Example value: True
- Data type: Enumeration
- XQL attribute: *file_attributes.quarantined*

**DNS Records**
- Indicator type: Domain
- Description: All types of DNS records with a timestamp and their values (GRID)
- Example value: Type: A
- Data type: JSON
- XQL attribute: *dns*

**Certificates**
- Indicator type: Domain, URL
- Description: Any certificates issued for the domain
- Example value: Let's Encrypt: 01:AB:CD
- Data type: JSON
- XQL attribute: *certificates*

**WHOIS Records**
- Indicator type: Domain, IP
- Description: Any records from WHOIS about the domain (GRID)
- Example value: Name Servers: udns1.csudns.com
- Data type: JSON
- XQL attribute: *whois*

**Geo Country**
- Indicator type: IP
- Description: The country where the object is located
- Example value: United States
- Data type: Text
- XQL attribute: *geo.country*

**Geo Region**
- Indicator type: IP
- Description: The region where the object is located
- Example value: United States
- Data type: Text
- XQL attribute: *geo.location*
