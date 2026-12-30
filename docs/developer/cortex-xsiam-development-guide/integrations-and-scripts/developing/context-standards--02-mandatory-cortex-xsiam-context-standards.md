# Context standards

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Developing > Context standards
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/developing/context-standards
Products: cortex-xsiam
Summary: Cortex XSIAM standards for structuring context data returned by integration commands and scripts.
Part: 2 of 5
### Mandatory Cortex XSIAM context standards

Use the standard context schemas for system indicators and the DBot Score object. Do not create this output manually. Use the built-in classes described in [context use cases](context-and-outputs.md).

<details>

<summary>File</summary>

Use this schema for a file indicator or binary file. The file can be checked for reputation or sent to a sandbox.

```json
"File": {
        "Name": "STRING, The full file name (including file extension).",
        "EntryID": "STRING, The ID for locating the file in the War Room.",
        "Size": "INT, The size of the file in bytes.",
        "MD5": "STRING, The MD5 hash of the file.",
        "SHA1": "STRING, The SHA1 hash of the file.",
        "SHA256": "STRING, The SHA256 hash of the file.",
        "SHA512": "STRING, The SHA512 hash of the file.",
        "SSDeep": "STRING, The ssdeep hash of the file (same as displayed in file entries).",
        "Extension": "STRING, The file extension, for example: 'xls'.",
        "Type": "STRING, The file type, as determined by libmagic (same as displayed in file entries).",
        "Hostname": "STRING, The name of the host where the file was found. Should match Path.",
        "Path": "STRING, The path where the file is located.",
        "Company": "STRING, The name of the company that released a binary.",
        "ProductName": "STRING, The name of the product to which this file belongs.",
        "DigitalSignature": {
            "Publisher": "STRING, The publisher of the digital signature for the file."
        },
        "Actor": "STRING, The actor reference.",
        "Tags": "STRING, Tags of the file.",
        "Signature": {
            "Authentihash": "STRING, The authentication hash.",
            "Copyright": "STRING, Copyright information.",
            "Description": "STRING, A description of the signature.",
            "FileVersion": "STRING, The file version.",
            "InternalName": "STRING, The internal name of the file.",
            "OriginalName": "STRING, The original name of the file."            
        },
        "Malicious": {
             "Vendor": "STRING, The vendor that reported the file as malicious.",
             "Description": "STRING, A description explaining why the file was determined to be malicious."
        },
        "EntityA": "STRING, The source of the relationship.",
        "EntityB": "STRING, The destination of the relationship.",
        "Relationship": "STRING, The name of the relationship.",
        "EntityAType": "STRING, The type of the source of the relationship.",
        "EntityBType": "STRING, The type of the destination of the relationship.",
        "FeedRelatedIndicators": {
             "value": "STRING, Indicators that are associated with the file.",
             "type": "STRING, The type of the indicators that are associated with the file",
             "description": "STRING, The description of the indicators that are associated with the file."
        },
        "MalwareFamily": "STRING, The malware family associated with the file.",
        "Campaign": "STRING, The campaign associated with the file.",
        "TrafficLightProtocol": "STRING, The Traffic Light Protocol (TLP) color that is suitable for the file.",
        "CommunityNotes": {
            "note": "STRING, Notes on the file that were given by the community.",
            "timestamp": "DATE, The time in which the note was published."
        },
        "Publications": {
            "source": "STRING, The source in which the article was published.",
            "title": "STRING, The name of the article.",
            "link": "STRING, A link to the original article.",
            "timestamp": "DATE, The time in which the article was published."
        },
        "Behavior": {
            "details": "STRING, The technical details which are relevant to the behavior.",
            "title": "STRING, The behavior associated with the file."
        },
        "ThreatTypes": {
            "threatcategory": "STRING, The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.",
            "threatcategoryconfidence": "STRING, Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware."
        },
        "Imphash": "STRING, The Imphash hash of the file.",
        "Quarantined": "BOOL, Is the file quarantined or not.",
        "Organization": "STRING, The organization of the file.",
        "AssociatedFileNames": "STRING, File names that are known as associated to the file."
}
```

In YAML

```yaml
outputs:
- contextPath: File.Name
  description: The full file name (including file extension).
  type: String
- contextPath: File.EntryID
  description: The ID for locating the file in the War Room.
  type: String
- contextPath: File.Size
  description: The size of the file in bytes.
  type: Number
- contextPath: File.MD5
  description: The MD5 hash of the file.
  type: String
- contextPath: File.SHA1
  description: The SHA1 hash of the file.
  type: String
- contextPath: File.SHA256
  description: The SHA256 hash of the file.
  type: String
- contextPath: File.SHA512
  description: The SHA512 hash of the file.
  type: String
- contextPath: File.SSDeep
  description: The ssdeep hash of the file (same as displayed in file entries).
  type: String
- contextPath: File.Extension
  description: "The file extension, for example: 'xls'."
  type: String
- contextPath: File.Type
  description: The file type, as determined by libmagic (same as displayed in file entries).
  type: String
- contextPath: File.Hostname
  description: The name of the host where the file was found. Should match Path.
  type: String
- contextPath: File.Path
  description: The path where the file is located.
  type: String
- contextPath: File.Company
  description: The name of the company that released a binary.
  type: String
- contextPath: File.ProductName
  description: The name of the product to which this file belongs.
  type: String
- contextPath: File.DigitalSignature.Publisher
  description: The publisher of the digital signature for the file.
  type: String
- contextPath: File.Actor
  description: The actor reference.
  type: String
- contextPath: File.Tags
  description: (List) Tags of the file.
  type: Unknown
- contextPath: File.FeedRelatedIndicators.value
  description: Indicators that are associated with the file.
  type: String
- contextPath: File.FeedRelatedIndicators.type
  description: The type of the indicators that are associated with the file.
  type: String
- contextPath: File.FeedRelatedIndicators.description
  description: The description of the indicators that are associated with the file.
  type: String
- contextPath: File.MalwareFamily
  description: The malware family associated with the file.
  type: String
- contextPath: File.Signature.Authentihash
  description: The authentication hash.
  type: String
- contextPath: File.Signature.Copyright
  description: Copyright information.
  type: String
- contextPath: File.Signature.Description
  description: A description of the signature.
  type: String
- contextPath: File.Signature.FileVersion
  description: The file version.
  type: String
- contextPath: File.Signature.InternalName
  description: The internal name of the file.
  type: String
- contextPath: File.Signature.OriginalName
  description: The original name of the file.
  type: String
- contextPath: File.Malicious.Vendor
  description: The vendor that reported the file as malicious.
  type: String
- contextPath: File.Malicious.Description
  description: A description explaining why the file was determined to be malicious.
  type: String
- contextPath: File.Relationships.EntityA
  description: The source of the relationship.
  type: string
- contextPath: File.Relationships.EntityB
  description: The destination of the relationship.
  type: string
- contextPath: File.Relationships.Relationship
  description: The name of the relationship.
  type: string
- contextPath: File.Relationships.EntityAType
  description: The type of the source of the relationship.
  type: string
- contextPath: File.Relationships.EntityBType
  description: The type of the destination of the relationship.
  type: string
- contextPath: File.Campaign
  description: The campaign associated with the file.
  type: String
- contextPath: File.TrafficLightProtocol
  description: The Traffic Light Protocol (TLP) color that is suitable for the file.
  type: String
- contextPath: File.CommunityNotes.note
  description: Notes on the file that were given by the community.
  type: String
- contextPath: File.CommunityNotes.timestamp
  description: The time in which the note was published.
  type: Date
- contextPath: File.Publications.source
  description: The source in which the article was published.
  type: String
- contextPath: File.Publications.title
  description: The name of the article.
  type: String
- contextPath: File.Publications.link
  description: A link to the original article.
  type: String
- contextPath: File.Publications.timestamp
  description: The time in which the article was published.
  type: Date
- contextPath: File.Behavior.details
  description: The technical details which are relevant to the behavior.
  type: String
- contextPath: File.Behavior.title
  description: The behavior associated with the file.
  type: String
- contextPath: File.ThreatTypes.threatcategory
  description: The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.
  type: String
- contextPath: File.ThreatTypes.threatcategoryconfidence
  description: Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware.
  type: String
- contextPath: File.Imphash
  description: The Imphash hash of the file.
  type: String
- contextPath: File.Quarantined
  description: Is the file quarantined or not.
  type: Bool
- contextPath: File.Organization
  description: The organization of the file.
  type: String
- contextPath: File.AssociatedFileNames
  description: File names that are known as associated to the file.
  type: String
```

</details>

<details>

<summary>IP</summary>

Use this schema for an IP address entity:

```json
"IP": {
    "Address": "STRING, IP address",
    "EntityA": "STRING, The source of the relationship.",
    "EntityB": "STRING, The destination of the relationship.",
    "Relationship": "STRING, The name of the relationship.",
    "EntityAType": "STRING, The type of the source of the relationship.",
    "EntityBType": "STRING, The type of the destination of the relationship.",
    "ASN": "STRING, The autonomous system name for the IP address, for example: 'AS8948'.",
    "Hostname": "STRING, The hostname that is mapped to this IP address.",
    "Geo":{
        "Location": "STRING, The geolocation where the IP address is located, in the format: latitude:longitude.",
        "Country": "STRING, The country in which the IP address is located.",
        "Description": "STRING, Additional information about the location."
    },
    "DetectionEngines": "NUMBER, The total number of engines that checked the indicator.",
    "PositiveDetections": "NUMBEr, The number of engines that positively detected the indicator as malicious.",
    "Malicious":{
        "Vendor": "STRING, The vendor reporting the IP address as malicious.",
        "Description": "STRING, A description explaining why the IP address was reported as malicious."
    },
    "Tags": "STRING, Tags of the IP.",
    "FeedRelatedIndicators": {
         "value": "STRING, Indicators that are associated with the IP.",
         "type": "STRING, The type of the indicators that are associated with the IP",
         "description": "STRING, The description of the indicators that are associated with the IP."
    },
    "MalwareFamily": "STRING, The malware family associated with the IP.",
    "Organization": {
         "Name": "STRING, The organization of the IP.",
         "Type": "STRING, The organization type of the IP."
    },
    "ASOwner": "STRING, The autonomous system owner of the IP.",
    "Region": "STRING, The region in which the IP is located.",
    "Port": "STRING, Ports that are associated with the IP.",
    "Internal": "BOOL, Whether or not the IP is internal or external.",
    "UpdatedDate": "DATE, The date that the IP was last updated.",
    "Registrar": {
        "Abuse":{
            "Name": "STRING, The name of the contact for reporting abuse.",
            "Address": "STRING, The address of the contact for reporting abuse.",
            "Country": "STRING, The country of the contact for reporting abuse.",
            "Network": "STRING, The network of the contact for reporting abuse.",
            "Phone": "STRING, The phone number of the contact for reporting abuse.",
            "Email": "STRING, The email address of the contact for reporting abuse."
    }},
    "Campaign": "STRING, The campaign associated with the IP.",
    "TrafficLightProtocol": "STRING, The Traffic Light Protocol (TLP) color that is suitable for the IP.",
    "CommunityNotes": {
        "note": "STRING, Notes on the IP that were given by the community.",
        "timestamp": "DATE, The time in which the note was published."
    },
    "Publications": {
        "source": "STRING, The source in which the article was published.",
        "title": "STRING, The name of the article.",
        "link": "STRING, A link to the original article.",
        "timestamp": "DATE, The time in which the article was published."
    },
    "ThreatTypes": {
        "threatcategory": "STRING, The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.",
        "threatcategoryconfidence": "STRING, Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware."
    }
}
```

In YAML

```yaml
outputs:
- contextPath: IP.Address
  description: IP address
  type: String
- contextPath: IP.Relationships.EntityA
  description: The source of the relationship.
  type: string
- contextPath: IP.Relationships.EntityB
  description: The destination of the relationship.
  type: string
- contextPath: IP.Relationships.Relationship
  description: The name of the relationship.
  type: string
- contextPath: IP.Relationships.EntityAType
  description: The type of the source of the relationship.
  type: string
- contextPath: IP.Relationships.EntityBType
  description: The type of the destination of the relationship.
  type: string
- contextPath: IP.ASN
  description: 'The autonomous system name for the IP address, for example: "AS8948".'
  type: String
- contextPath: IP.Hostname
  description: The hostname that is mapped to this IP address.
  type: String
- contextPath: IP.Geo.Location
  description: 'The geolocation where the IP address is located, in the format: latitude:longitude.'
  type: String
- contextPath: IP.Geo.Country
  description: The country in which the IP address is located.
  type: String
- contextPath: IP.Geo.Description
  description: Additional information about the location.
  type: String
- contextPath: IP.DetectionEngines
  description: The total number of engines that checked the indicator.
  type: Number
- contextPath: IP.PositiveDetections
  description: The number of engines that positively detected the indicator as malicious.
  type: Number
- contextPath: IP.Malicious.Vendor
  description: The vendor reporting the IP address as malicious.
  type: String
- contextPath: IP.Malicious.Description
  description: A description explaining why the IP address was reported as malicious.
  type: String
- contextPath: IP.Tags
  description: (List) Tags of the IP.
  type: Unknown
- contextPath: IP.FeedRelatedIndicators.value
  description: Indicators that are associated with the IP.
  type: String
- contextPath: IP.FeedRelatedIndicators.type
  description: The type of the indicators that are associated with the IP.
  type: String
- contextPath: IP.FeedRelatedIndicators.description
  description: The description of the indicators that are associated with the IP.
  type: String
- contextPath: IP.MalwareFamily
  description: The malware family associated with the IP.
  type: String
- contextPath: IP.Organization.Name
  description: The organization of the IP.
  type: String
- contextPath: IP.Organization.Type
  description: The organization type of the IP.
  type: String
- contextPath: IP.ASOwner
  description: The autonomous system owner of the IP.
  type: String
- contextPath: IP.Region
  description: The region in which the IP is located.
  type: String
- contextPath: IP.Port
  description: Ports that are associated with the IP.
  type: String
- contextPath: IP.Internal
  description: Whether or not the IP is internal or external.
  type: Bool
- contextPath: IP.UpdatedDate
  description: The date that the IP was last updated.
  type: Date
- contextPath: IP.Registrar.Abuse.Name
  description: The name of the contact for reporting abuse.
  type: String
- contextPath: IP.Registrar.Abuse.Address
  description: The address of the contact for reporting abuse.
  type: String
- contextPath: IP.Registrar.Abuse.Country
  description: The country of the contact for reporting abuse.
  type: String
- contextPath: IP.Registrar.Abuse.Network
  description: The network of the contact for reporting abuse.
  type: String
- contextPath: IP.Registrar.Abuse.Phone
  description: The phone number of the contact for reporting abuse.
  type: String
- contextPath: IP.Registrar.Abuse.Email
  description: The email address of the contact for reporting abuse.
  type: String
- contextPath: IP.Campaign
  description: The campaign associated with the IP.
  type: String
- contextPath: IP.TrafficLightProtocol
  description: The Traffic Light Protocol (TLP) color that is suitable for the IP.
  type: String
- contextPath: IP.CommunityNotes.note
  description: Notes on the IP that were given by the community.
  type: String
- contextPath: IP.CommunityNotes.timestamp
  description: The time in which the note was published.
  type: Date
- contextPath: IP.Publications.source
  description: The source in which the article was published.
  type: String
- contextPath: IP.Publications.title
  description: The name of the article.
  type: String
- contextPath: IP.Publications.link
  description: A link to the original article.
  type: String
- contextPath: IP.Publications.timestamp
  description: The time in which the article was published.
  type: Date
- contextPath: IP.ThreatTypes.threatcategory
  description: The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.
  type: String
- contextPath: IP.ThreatTypes.threatcategoryconfidence
  description: Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware.
  type: String
```

</details>

<details>

<summary>Endpoint</summary>

Use this schema for an endpoint:

