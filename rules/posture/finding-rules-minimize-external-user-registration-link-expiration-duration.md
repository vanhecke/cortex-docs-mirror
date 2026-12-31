# Minimize External User Registration Link Expiration Duration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001849
FType: Minimize External User Registration Link Expiration Duration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimize-external-user-registration-link-expiration-duration

## Description

If "sn_ext_usr_reg.Reg_link_expiration_days" is not set to the recommended value of "3", then a registration link could be used by someone other than the intended user if the link is discovered later in time. Recommended Value: At most [ 3 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'sn_ext_usr_reg.Reg_link_expiration_days'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
