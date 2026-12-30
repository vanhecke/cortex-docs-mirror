# GCP Pub/Sub Topics are anonymously or publicly accessible misconfiguration detected in code

ID: appsec/appsec_gcp_99
Severity: Medium
Tags: cortex-cloud, appsec

Pub/Sub is commonly used for asynchronous communication for applications in GCP. Messages are published to a Pub/Sub Topic and the ability to publish a message is controlled via IAM policies. It is possible to make Pub/Sub Topics publicly or anonymously accessible. Public notification topics can expose sensitive data and are a target for data exfiltration. We recommend you ensure that neither anonymous or public access to Pub/Sub Topics is allowed.

## Response

Resource: google_pubsub_topic_iam_binding Field: members Resource: google_pubsub_topic_iam_member Field: member resource "google_pubsub_topic_iam_binding" "public_binding" { topic = google_pubsub_topic.example.name role = "roles/pubsub.publisher" members = [ - "allUsers", - "allAuthenticatedUsers", ] } --- resource "google_pubsub_topic_iam_member" "public_member" { topic = google_pubsub_topic.example.name role = "roles/pubsub.publisher" - member = "allUsers" - member = "allAuthenticatedUsers" }
