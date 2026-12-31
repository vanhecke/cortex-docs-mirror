# Escape XML Response
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001900
FType: Escape XML Response is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/escape-xml-response

## Description

If "glide.soaprequest.unescape_xml_response" is not set to the recommended value of "False", then XML responses will not be escaped. This can lead to XML injection attack. The injection of unintended XML content into an XML message can alter the intended logic of an application, and XML Injection can cause the insertion of malicious content into resulting documents. Recommended Value: Should be equal to [ FALSE ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.soaprequest.unescape_xml_response'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
