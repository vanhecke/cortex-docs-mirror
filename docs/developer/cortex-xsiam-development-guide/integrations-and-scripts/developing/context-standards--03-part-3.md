# Context standards

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Developing > Context standards
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/developing/context-standards
Products: cortex-xsiam
Summary: Cortex XSIAM standards for structuring context data returned by integration commands and scripts.
Part: 3 of 5
```json
"Endpoint": {
    "Hostname": "STRING, The endpoint's hostname.",
    "EntityA": "STRING, The source of the relationship.",
    "EntityB": "STRING, The destination of the relationship.",
    "Relationship": "STRING, The name of the relationship.",
    "EntityAType": "STRING, The type of the source of the relationship.",
    "EntityBType": "STRING, The type of the destination of the relationship.",
    "ID": "STRING, The endpoint's ID.",
    "IPAddress": "STRING, The endpoint's IP address OR LIST, one or more IP addresses.",
    "Domain": "STRING, The endpoint's domain.",
    "MACAddress": "STRING, The endpoint's MAC address.",
    "DHCPServer": "STRING, The DHCP server of the endpoint.",
    "OS": "STRING, The endpoint's operation system.",
    "OSVersion": "STRING, The endpoint's operation system version.",
    "BIOSVersion": "STRING, The endpoint's BIOS version.",
    "Model": "STRING, The model of the machine or device.",
    "Memory": "INT, Memory on this endpoint.",
    "Processors": "INT, The number of processors.",
    "Processor": "STRING, The model of the processor.",
    "IsIsolated": "STRING, The endpoint's isolation status.",
    "Status": "STRING, The endpoint's status.",
    "Vendor": "STRING, The integration name of the endpoint vendor."

}
```

In YAML

```yaml
    outputs:
    - contextPath: Endpoint.Hostname
      description: The endpoint's hostname.
      type: String
    - contextPath: Endpoint.Relationships.EntityA
      description: The source of the relationship.
      type: string
    - contextPath: Endpoint.Relationships.EntityB
      description: The destination of the relationship.
      type: string
    - contextPath: Endpoint.Relationships.Relationship
      description: The name of the relationship.
      type: string
    - contextPath: Endpoint.Relationships.EntityAType
      description: The type of the source of the relationship.
      type: string
    - contextPath: Endpoint.Relationships.EntityBType
      description: The type of the destination of the relationship.
      type: string
    - contextPath: Endpoint.OS
      description: The endpoint's operation system.
      type: String
    - contextPath: Endpoint.IPAddress
      description: The endpoint's IP address.
      type: String
    - contextPath: Endpoint.ID
      description: The endpoint's ID.
      type: String
    - contextPath: Endpoint.Status
      description: The endpoint's status.
      type: String
    - contextPath: Endpoint.IsIsolated
      description: The endpoint's isolation status.
      type: String
    - contextPath: Endpoint.MACAddress
      description: The endpoint's MAC address.
      type: String
    - contextPath: Endpoint.Vendor
      description: The integration name of the endpoint vendor.
      type: String
    - contextPath: Endpoint.Domain
      description: The endpoint's domain.
      type: String
    - contextPath: Endpoint.DHCPServer
      description: The DHCP server of the endpoint.
      type: String
    - contextPath: Endpoint.OSVersion
      description: The endpoint's operating system version.
      type: String
    - contextPath: Endpoint.BIOSVersion
      description: The endpoint's BIOS version.
      type: String
    - contextPath: Endpoint.Model
      description: The model of the machine or device.
      type: String
    - contextPath: Endpoint.Memory
      description: Memory on this endpoint.
      type: Int
    - contextPath: Endpoint.Processors
      description: The number of processors.
      type: Int
    - contextPath: Endpoint.Processor
      description: The model of the processor.
      type: String
```

</details>

<details>

<summary>Email Object</summary>

Use this schema for an email object:

```json
"Email": {
    "To": "STRING, The recipient of the email.",
    "From": "STRING, The sender of the email.",
    "CC": "STRING, Email addresses CC'ed to the email.",
    "BCC": "STRING, Email addresses BCC'ed to the email.",
    "EntityA": "STRING, The source of the relationship.",
    "EntityB": "STRING, The destination of the relationship.",
    "Relationship": "STRING, The name of the relationship.",
    "EntityAType": "STRING, The type of the source of the relationship.",
    "EntityBType": "STRING, The type of the destination of the relationship.",
    "Format": "STRING, The format of the email.",
    "Body/HTML": "STRING, The HTML version of the email.",
    "Body/Text": "STRING, The plain-text version of the email.",
    "Subject": "STRING, The subject of the email.",
    "Headers": "STRING, The headers of the email."
}
```

In YAML

```yaml
outputs:
- contextPath: Email.To
  description: The recipient of the email.
  type: String
- contextPath: Email.From
  description: The sender of the email.
  type: String
- contextPath: Email.CC
  description: Email addresses CC'ed to the email.
  type: String
- contextPath: Email.BCC
  description: Email addresses BCC'ed to the email.
  type: String
- contextPath: Email.Format
  description: The format of the email.
  type: String
- contextPath: Email.Relationships.EntityA
  description: The source of the relationship.
  type: string
- contextPath: Email.Relationships.EntityB
  description: The destination of the relationship.
  type: string
- contextPath: Email.Relationships.Relationship
  description: The name of the relationship.
  type: string
- contextPath: Email.Relationships.EntityAType
  description: The type of the source of the relationship.
  type: string
- contextPath: Email.Relationships.EntityBType
  description: The type of the destination of the relationship.
  type: string
- contextPath: Email.Body/HTML
  description: The HTML version of the email.
  type: String
- contextPath: Email.Body/Text
  description: The plain-text version of the email.
  type: String
- contextPath: Email.Subject
  description: The subject of the email.
  type: String
- contextPath: Email.Headers
  description: The headers of the email.
  type: String
- contextPath: Email.Attachment
  description: List<String> Entry IDs of email attachments
  type: Unknown
```

</details>

<details>

<summary>Domain</summary>

Use this schema for a domain. For WHOIS data, nest the entity under the `WHOIS` key.

```json
"Domain": {
    "Name": "STRING, The domain name, for example: 'google.com'.",
    "EntityA": "STRING, The source of the relationship.",
    "EntityB": "STRING, The destination of the relationship.",
    "Relationship": "STRING, The name of the relationship.",
    "EntityAType": "STRING, The type of the source of the relationship.", 
    "EntityBType": "STRING, The type of the destination of the relationship.",
    "DNS": "STRING, A list of IP objects resolved by DNS.",
    "DetectionEngines": "NUMBER, The total number of engines that checked the indicator.",
    "PositiveDetections": "NUMBER, The number of engines that positively detected the indicator as malicious.",
    "CreationDate": "DATE, The date that the domain was created.",
    "UpdatedDate": "DATE, The date that the domain was last updated.",
    "ExpirationDate": "DATE, The expiration date of the domain.",
    "DomainStatus": "STRING, The status of the domain.",
    "NameServers": "STRING, Name servers of the domain.",
    "Organization": "STRING, The organization of the domain.",
    "Subdomains": "STRING, Subdomains of the domain.",
    "Admin": {
        "Country": "STRING, The country of the domain administrator.",
        "Email": "STRING, The email address of the domain administrator.",
        "Name": "STRING, The name of the domain administrator.",
        "Phone": "STRING, The phone number of the domain administrator."
    },
    "Registrant": {
        "Country": "STRING, The country of the registrant.",
        "Email": "STRING, The email address of the registrant.",
        "Name": "STRING, The name of the registrant.",
        "Phone": "STRING, The phone number for receiving abuse reports."
    },
    "Tags": "STRING, Tags of the domain.",
    "FeedRelatedIndicators": {
         "value": "STRING, Indicators that are associated with the domain.",
         "type": "STRING, The type of the indicators that are associated with the domin",
         "description": "STRING, The description of the indicators that are associated with the domain."
    },
    "MalwareFamily": "STRING, The malware family associated with the domain.",
    "WHOIS": {
        "DomainStatus": "STRING, The status of the domain.",
        "NameServers": "STRING, A list of name servers, for example: 'ns1.bla.com, ns2.bla.com'.",
        "CreationDate": "DATE, The date that the domain was created.",
        "UpdatedDate": "DATE, The date that the domain was last updated.",
        "ExpirationDate": "DATE, The date that the domain expires.",
        "Registrant": {
            "Name": "STRING, The name of the registrant.",
            "Email": "STRING, The email address of the registrant.",
            "Phone": "STRING, The phone number of the registrant."
        },
        "Registrar": {
            "Name": "STRING, The name of the registrar, for example: 'GoDaddy'.",
            "AbuseEmail": "STRING, The email address of the contact for reporting abuse.",
            "AbusePhone": "STRING, The phone number of contact for reporting abuse."
        },
        "Admin": {
            "Name": "STRING, The name of the domain administrator.",
            "Email": "STRING, The email address of the domain administrator.",
            "Phone": "STRING, The phone number of the domain administrator."
        }
    },
    "WHOIS/History": "List of Whois objects",
    "Malicious":{
        "Vendor": "STRING, The vendor reporting the domain as malicious.",
        "Description": "STRING, A description explaining why the domain was reported as malicious."
    },
   "DomainIDNName": "STRING, The internationalized domain name (IDN) of the domain.",
   "Port": "STRING, Ports that are associated with the domain.",
   "Internal": "BOOL, Whether or not the domain is internal or external.",
   "Category": "STRING, The category associated with the indicator.",
   "Campaign": "STRING, The campaign associated with the domain.",
   "TrafficLightProtocol": "STRING, The Traffic Light Protocol (TLP) color that is suitable for the domain.",
   "ThreatTypes": {
        "threatcategory": "STRING, The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.",
        "threatcategoryconfidence": "STRING, Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware."
   },
   "Geo":{
        "Location": "STRING, The geolocation where the domain address is located, in the format: latitude:longitude.",
        "Country": "STRING, The country in which the domain address is located.",
        "Description": "STRING, Additional information about the location."
   },
   "Tech": {
       "Country": "STRING, The country of the domain technical contact.",
       "Name": "STRING, The name of the domain technical contact.",
       "Organization": "STRING, The organization of the domain technical contact.",
       "Email": "STRING, The email address of the domain technical contact."
   },
   "CommunityNotes": {
        "note": "STRING, Notes on the domain that were given by the community.",
        "timestamp": "DATE, The time in which the note was published."
   },
   "Publications": {
        "source": "STRING, The source in which the article was published.",
        "title": "STRING, The name of the article.",
        "link": "STRING, A link to the original article.",
        "timestamp": "DATE, The time in which the article was published."
   },
   "Billing": "STRING, The billing address of the domain."
   
}
```

In YAML

```yaml
outputs:
- contextPath: Domain.Name
  description: 'The domain name, for example: "google.com".'
  type: String
- contextPath: Domain.Relationships.EntityA
  description: The source of the relationship.
  type: string
- contextPath: Domain.Relationships.EntityB
  description: The destination of the relationship.
  type: string
- contextPath: Domain.Relationships.Relationship
  description: The name of the relationship.
  type: string
- contextPath: Domain.Relationships.EntityAType
  description: The type of the source of the relationship.
  type: string
- contextPath: Domain.Relationships.EntityBType
  description: The type of the destination of the relationship.
  type: string
- contextPath: Domain.DNS
  description: A list of IP objects resolved by DNS.
  type: String
- contextPath: Domain.DetectionEngines
  description: The total number of engines that checked the indicator.
  type: Number
- contextPath: Domain.PositiveDetections
  description: The number of engines that positively detected the indicator as malicious.
  type: Number
- contextPath: Domain.CreationDate
  description: The date that the domain was created.
  type: Date
- contextPath: Domain.UpdatedDate
  description: The date that the domain was last updated.
  type: String
- contextPath: Domain.ExpirationDate
  description: The expiration date of the domain.
  type: Date
- contextPath: Domain.DomainStatus
  description: The status of the domain.
  type: Datte
- contextPath: Domain.NameServers
  description: (List<String>) Name servers of the domain.  
  type: Unknown
- contextPath: Domain.Organization
  description: The organization of the domain.
  type: String
- contextPath: Domain.Subdomains
  description: (List<String>) Subdomains of the domain.
  type: Unknown
- contextPath: Domain.Admin.Country
  description: The country of the domain administrator.
  type: String
- contextPath: Domain.Admin.Email
  description: The email address of the domain administrator.
  type: String
- contextPath: Domain.Admin.Name
  description: The name of the domain administrator.
  type: String
- contextPath: Domain.Admin.Phone
  description: The phone number of the domain administrator.
  type: String
- contextPath: Domain.Registrant.Country
  description: The country of the registrant.
  type: String
- contextPath: Domain.Registrant.Email
  description: The email address of the registrant.
  type: String
- contextPath: Domain.Registrant.Name
  description: The name of the registrant.
  type: String
- contextPath: Domain.Registrant.Phone
  description: The phone number for receiving abuse reports.
  type: String
- contextPath: Domain.Tags
  description: (List) Tags of the domain.
  type: Unknown
- contextPath: Domain.FeedRelatedIndicators.value
  description: Indicators that are associated with the domain.
  type: String
- contextPath: Domain.FeedRelatedIndicators.type
  description: The type of the indicators that are associated with the domain.
  type: String
- contextPath: Domain.FeedRelatedIndicators.description
  description: The description of the indicators that are associated with the domain.
  type: String
- contextPath: Domain.MalwareFamily
  description: The malware family associated with the domain.
  type: String
- contextPath: Domain.WHOIS.DomainStatus
  description: The status of the domain.
  type: String
- contextPath: Domain.WHOIS.NameServers
  description: (List<String>) Name servers of the domain.
  type: String
- contextPath: Domain.WHOIS.CreationDate
  description: The date that the domain was created.
  type: Date
- contextPath: Domain.WHOIS.UpdatedDate
  description: The date that the domain was last updated.
  type: Date
- contextPath: Domain.WHOIS.ExpirationDate
  description: The expiration date of the domain.
  type: Date
- contextPath: Domain.WHOIS.Registrant.Name
  description: The name of the registrant.
  type: String
- contextPath: Domain.WHOIS.Registrant.Email
  description: The email address of the registrant.
  type: String
- contextPath: Domain.WHOIS.Registrant.Phone
  description: The phone number of the registrant.
  type: String
- contextPath: Domain.WHOIS.Registrar.Name
  description: 'The name of the registrar, for example: "GoDaddy"'
  type: String
- contextPath: Domain.WHOIS.Registrar.AbuseEmail
  description: The email address of the contact for reporting abuse.
  type: String
- contextPath: Domain.WHOIS.Registrar.AbusePhone
  description: The phone number of contact for reporting abuse.
  type: String
- contextPath: Domain.WHOIS.Admin.Name
  description: The name of the domain administrator.
  type: String
- contextPath: Domain.WHOIS.Admin.Email
  description: The email address of the domain administrator.
  type: String
- contextPath: Domain.WHOIS.Admin.Phone
  description: The phone number of the domain administrator.
  type: String
- contextPath: Domain.WHOIS/History
  description: List of Whois objects
  type: String
- contextPath: Domain.Malicious.Vendor
  description: The vendor reporting the domain as malicious.
  type: String
- contextPath: Domain.Malicious.Description
  description: A description explaining why the domain was reported as malicious.
  type: String
- contextPath: Domain.DomainIDNName
  description: The internationalized domain name (IDN) of the domain.
  type: String
- contextPath: Domain.Port
  description: Ports that are associated with the domain.
  type: String
- contextPath: Domain.Internal
  description: Whether or not the domain is internal or external.
  type: Bool
- contextPath: Domain.Category
  description: The category associated with the indicator.
  type: String
- contextPath: Domain.Campaign
  description: The campaign associated with the domain.
  type: String
- contextPath: Domain.TrafficLightProtocol
  description: The Traffic Light Protocol (TLP) color that is suitable for the domain.
  type: String
- contextPath: Domain.ThreatTypes.threatcategory
  description: The threat category associated to this indicator by the source vendor. For example, Phishing, Control, TOR, etc.
  type: String
- contextPath: Domain.ThreatTypes.threatcategoryconfidence
  description: Threat Category Confidence is the confidence level provided by the vendor for the threat type category For example a confidence of 90 for threat type category 'malware' means that the vendor rates that this is 90% confidence of being a malware.
  type: String
- contextPath: Domain.Geo.Location
  description: 'The geolocation where the domain address is located, in the format: latitude:longitude.'
  type: String
- contextPath: Domain.Geo.Country
  description: The country in which the domain address is located.
  type: String
- contextPath: Domain.Geo.Description
  description: Additional information about the location.
  type: String
- contextPath: Domain.Tech.Country
  description: The country of the domain technical contact.
  type: String
- contextPath: Domain.Tech.Name
  description: The name of the domain technical contact.
  type: String
- contextPath: Domain.Tech.Organization
  description: The organization of the domain technical contact.
  type: String
- contextPath: Domain.Tech.Email
  description: The email address of the domain technical contact.
  type: String
- contextPath: Domain.CommunityNotes.note
  description: Notes on the domain that were given by the community.
  type: String
- contextPath: Domain.CommunityNotes.timestamp
  description: The time in which the note was published.
  type: Date
- contextPath: Domain.Publications.source
  description: The source in which the article was published.
  type: String
- contextPath: Domain.Publications.title
  description: The name of the article.
  type: String
- contextPath: Domain.Publications.link
  description: A link to the original article.
  type: String
- contextPath: Domain.Publications.timestamp
  description: The time in which the article was published.
  type: Date
- contextPath: Domain.Billing
  description: The billing address of the domain.
  type: String
```

</details>

<details>

<summary>URL</summary>

Use this schema for a URL entity:

