# Set who can use Dropbox Rewind to recover files after something goes wrong

ID: posture/finding-rules-set-who-can-use-dropbox-rewind-to-recover-files-after-something-goes-wrong
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dropbox Rewind is a tool that lets you undo a large number of changes at once. It’s most useful when a major data-loss incident occurs, like if a virus infects your account. Recommended Value: Should be equal to [ Only team admins ]

## Response

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Rewind' option under 'Content' section. Select suggested value for 'Set who can rewind folders' dropdown. Click on 'Save' button.
