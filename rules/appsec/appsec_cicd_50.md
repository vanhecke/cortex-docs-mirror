# Jenkins provides read access to anonymous visitors

ID: appsec/appsec_cicd_50
Severity: Medium
Tags: cortex-cloud, appsec

Anonymous visitors with network access to the Jenkins instance has read access to it without being required to authenticate, allowing anonymous attackers to expose information on the instance, such as: • Console outputs of executed jobs. • Job names. • Credentials IDs. • Registered users. • Available nodes.

## Response

Prevent anonymous visitors from having read access on the Jenkins instance. On the Jenkins instance, under Manage Jenkins, browse to Configure Global Security. Under Authorization, uncheck the Allow anonymous read access checkbox.
