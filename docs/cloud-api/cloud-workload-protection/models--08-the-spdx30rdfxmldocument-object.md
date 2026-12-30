# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
Part: 8 of 9
## The SPDX30RdfXmlDocument object

```yaml
components:
  schemas:
    SPDX30RdfXmlDocument:
      xml:
        name: rdf:RDF
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: 'SPDX 3.0 document in RDF/XML serialization. The root element is rdf:RDF containing rdf:Description elements. Each Description represents an SPDX element (CreationInfo, SoftwareAgent, Tool, SpdxDocument, software_Package, Relationship, etc.) identified by rdf:about or rdf:nodeID attributes. Child elements use SPDX namespaces (ns1=Core, ns2=Software, ns3=SimpleLicensing).

        '
      properties:
        descriptions:
          type: array
          xml:
            wrapped: false
          items:
            "$ref": "#/components/schemas/SPDX30RdfDescription"
          description: The RDF Description elements representing SPDX 3.0 graph nodes.
    SPDX30RdfDescription:
      xml:
        name: rdf:Description
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: 'An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.

        '
      properties:
        about:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
        nodeID:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The blank node identifier (e.g. creationInfo).
        type:
          "$ref": "#/components/schemas/SPDX30RdfType"
        specVersion:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The SPDX specification version.
        created:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The creation timestamp.
        createdBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creator agent.
        createdUsing:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the tool used for creation.
        name:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The name of the element.
        creationInfo:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creation info element.
        dataLicense:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The data license for the document.
        rootElement:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the root element.
        element:
          type: array
          items:
            type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: References to elements in the document.
        suppliedBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the supplier agent.
        from:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The source element of a relationship.
        to:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The target element of a relationship.
        relationshipType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of relationship.
        externalIdentifierType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of external identifier.
        identifier:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The identifier value.
        packageVersion:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The version of the software package.
        downloadLocation:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The download location of the software package.
        packageUrl:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The Package URL (purl) of the software package.
        primaryPurpose:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The primary purpose of the software package.
        copyrightText:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The copyright text of the software package.
        licenseText:
          type: string
          xml:
            prefix: ns3
            namespace: https://spdx.org/rdf/3.0.1/terms/SimpleLicensing/
          description: The license text for a listed license.
    SPDX30RdfType:
      xml:
        name: rdf:type
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: RDF type element indicating the SPDX element type.
      properties:
        resource:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: 'The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

            '
```

## The SPDX30RdfDescription object

```yaml
components:
  schemas:
    SPDX30RdfDescription:
      xml:
        name: rdf:Description
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: 'An RDF Description element representing an SPDX 3.0 graph node. Identified by rdf:about (URI) or rdf:nodeID (blank node). Contains rdf:type to indicate the SPDX element type, and namespaced child elements for properties.

        '
      properties:
        about:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The URI identifier for this element (e.g. urn:spdx:pkg-openssl-0).
        nodeID:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: The blank node identifier (e.g. creationInfo).
        type:
          "$ref": "#/components/schemas/SPDX30RdfType"
        specVersion:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The SPDX specification version.
        created:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The creation timestamp.
        createdBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creator agent.
        createdUsing:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the tool used for creation.
        name:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The name of the element.
        creationInfo:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the creation info element.
        dataLicense:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The data license for the document.
        rootElement:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the root element.
        element:
          type: array
          items:
            type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: References to elements in the document.
        suppliedBy:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: Reference to the supplier agent.
        from:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The source element of a relationship.
        to:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The target element of a relationship.
        relationshipType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of relationship.
        externalIdentifierType:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The type of external identifier.
        identifier:
          type: string
          xml:
            prefix: ns1
            namespace: https://spdx.org/rdf/3.0.1/terms/Core/
          description: The identifier value.
        packageVersion:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The version of the software package.
        downloadLocation:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The download location of the software package.
        packageUrl:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The Package URL (purl) of the software package.
        primaryPurpose:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The primary purpose of the software package.
        copyrightText:
          type: string
          xml:
            prefix: ns2
            namespace: https://spdx.org/rdf/3.0.1/terms/Software/
          description: The copyright text of the software package.
        licenseText:
          type: string
          xml:
            prefix: ns3
            namespace: https://spdx.org/rdf/3.0.1/terms/SimpleLicensing/
          description: The license text for a listed license.
    SPDX30RdfType:
      xml:
        name: rdf:type
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: RDF type element indicating the SPDX element type.
      properties:
        resource:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: 'The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

            '
```

## The SPDX30RdfType object

```yaml
components:
  schemas:
    SPDX30RdfType:
      xml:
        name: rdf:type
        prefix: rdf
        namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
      type: object
      description: RDF type element indicating the SPDX element type.
      properties:
        resource:
          type: string
          xml:
            attribute: true
            prefix: rdf
            namespace: http://www.w3.org/1999/02/22-rdf-syntax-ns#
          description: 'The IRI of the SPDX type (e.g. https://spdx.org/rdf/3.0.1/terms/Core/CreationInfo, https://spdx.org/rdf/3.0.1/terms/Software/Package, https://spdx.org/rdf/3.0.1/terms/Core/Relationship).

            '
```

## The SPDX30GraphElement object

```yaml
components:
  schemas:
    SPDX30GraphElement:
      type: object
      description: A generic SPDX 3.0 graph element. The type field determines the element kind.
      properties:
        type:
          type: string
          description: The SPDX 3.0 element type (e.g. CreationInfo, software_Package, Relationship, SpdxDocument).
        "@id":
          type: string
          description: The blank node identifier (used by CreationInfo).
        spdxId:
          type: string
          description: The SPDX identifier for this element.
        creationInfo:
          type: string
          description: Reference to the creation info element.
        name:
          type: string
          description: The name of the element.
        specVersion:
          type: string
          description: The SPDX specification version.
        created:
          type: string
          description: The creation timestamp.
        createdBy:
          type: array
          items:
            type: string
          description: References to agents that created this element.
        createdUsing:
          type: array
          items:
            type: string
          description: References to tools used to create this element.
        dataLicense:
          type: string
          description: The data license for the document.
        rootElement:
          type: array
          items:
            type: string
          description: References to root elements of the document.
        element:
          type: array
          items:
            type: string
          description: References to all elements in the document.
        namespaceMap:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX30NamespaceMap"
          description: Namespace mappings for the document.
        software_packageVersion:
          type: string
          description: The version of the software package.
        suppliedBy:
          type: string
          description: Reference to the supplier agent.
        software_downloadLocation:
          type: string
          description: The download location of the software package.
        software_packageUrl:
          type: string
          description: The Package URL (purl) of the software package.
        software_primaryPurpose:
          type: string
          description: The primary purpose of the software package.
        software_copyrightText:
          type: string
          description: The copyright text of the software package.
        externalIdentifier:
          type: array
          items:
            "$ref": "#/components/schemas/SPDX30ExternalIdentifier"
          description: External identifiers for the element.
        simplelicensing_licenseText:
          type: string
          description: The license text for a listed license.
        relationshipType:
          type: string
          description: The type of relationship.
        from:
          type: string
          description: The source element of the relationship.
        to:
          type: array
          items:
            type: string
          description: The target elements of the relationship.
    SPDX30NamespaceMap:
      type: object
      description: A namespace mapping for an SPDX 3.0 document.
      properties:
        type:
          type: string
          description: Always NamespaceMap.
        prefix:
          type: string
          description: The namespace prefix.
        namespace:
          type: string
          description: The namespace URI.
    SPDX30ExternalIdentifier:
      type: object
      description: An external identifier for an SPDX 3.0 element.
      properties:
        type:
          type: string
          description: Always ExternalIdentifier.
        externalIdentifierType:
          type: string
          description: The type of external identifier (e.g. packageUrl).
        identifier:
          type: string
          description: The identifier value.
      required:
      - type
      - externalIdentifierType
      - identifier
```

## The SPDX30ExternalIdentifier object

```yaml
components:
  schemas:
    SPDX30ExternalIdentifier:
      type: object
      description: An external identifier for an SPDX 3.0 element.
      properties:
        type:
          type: string
          description: Always ExternalIdentifier.
        externalIdentifierType:
          type: string
          description: The type of external identifier (e.g. packageUrl).
        identifier:
          type: string
          description: The identifier value.
      required:
      - type
      - externalIdentifierType
      - identifier
```

## The SPDX30NamespaceMap object

```yaml
components:
  schemas:
    SPDX30NamespaceMap:
      type: object
      description: A namespace mapping for an SPDX 3.0 document.
      properties:
        type:
          type: string
          description: Always NamespaceMap.
        prefix:
          type: string
          description: The namespace prefix.
        namespace:
          type: string
          description: The namespace URI.
```

## The SPDX23CreationInfo object

```yaml
components:
  schemas:
    SPDX23CreationInfo:
      type: object
      description: Creation metadata for the SPDX 2.3 document.
      properties:
        created:
          type: string
          description: The date and time the SPDX document was created (ISO 8601).
        creators:
          type: array
          items:
            type: string
          description: Identifies who or what created the SPDX document.
      required:
      - created
      - creators
```

