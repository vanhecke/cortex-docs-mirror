# Anti-Virus Scanning

ID: posture/finding-rules-anti-virus-scanning
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

SAP Ariba can scan files uploaded using both the user interface and the SAP Ariba integration toolkit. Recommended Value: Should be equal to [ Yes ]

## Response

Remediation Instructions: Log into application using username and password. Click on Manage and then click on Core Administration option. Click Intelligent Configuration Manager Manage Configurations. Click on Continue to go to the Intelligent Configuration Manager workspace. Click on Buying and Invoicing tab. Click on Privacy Management tab. Select 'SAP-controlled Parameters' from type dropdown. Check the parameter status for 'Perform virus scan when upload file'.
