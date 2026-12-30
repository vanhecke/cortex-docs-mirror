# Session Expiration - team member

ID: posture/finding-rules-session-expiration-team-member
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Logs users out after inactivity to prevent unauthorized access. Recommended Value: Should be one of these values: [ 5 minutes ], [ 10 minutes ], [ 15 minutes ], [ 20 minutes ], [ 25 minutes ], [ 30 minutes ], [ 45 minutes ], [ 60 minutes ], [ 90 minutes ], [ 2 hours ], [ 4 hours ], [ 6 hours ], [ 8 hours ], [ 10 hours ], [ 12 hours ], [ 24 hours ], [ 1 week ], [ 2 weeks ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced. Scroll down to the Authentication section. Set session inactivity timeout to 30-60 minutes for agents. Set end-user timeout between 4-8 hours. Click Save.
