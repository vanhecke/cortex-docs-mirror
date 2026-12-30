# SAML 2.0 security enhancements

ID: posture/finding-rules-saml-2-0-security-enhancements
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensures that the status of the SAML 2.0 Single Sign-On plugin is active. Note: This plugin cannot be activated by Customer administrator and needs to be explicitly requested, to be enabled on the instance, as it requires elevated privileges to activate the plugin. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use search field to locate properties matching name any of the following plugin names: com.snc.integration.sso.multi com.snc.integration.sso.multi.ui com.snc.integration.sso.multi.installer com.snc.integration.sso.saml20.update1 com.snc.integration.sso.saml20 com.snc.integration.sso.saml20.lib If those plugins are defined, they will appear in the properties search results. If the plugins are defined, then click the plugin property of your interest from the search results to edit its value. Otherwise, click 'New' to define one of the properties above. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the new property, click 'Submit'.
