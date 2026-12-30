# Restrict Emails by Domain

ID: posture/finding-rules-restrict-emails-by-domain
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the comma-separated list of trusted domains used in the creation of users from incoming emails. Prerequisite properties “glide.email.read.active” and “glide.pop3readerjob.create_caller” will be enabled on activating this property. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.user.trusted_domain'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
