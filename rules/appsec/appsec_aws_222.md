# AWS DMS replication instance automatic version upgrade disabled misconfiguration detected in code

ID: appsec/appsec_aws_222
Severity: Low
Tags: cortex-cloud, appsec

When AWS Database Migration Service (AWS DMS) supports a new version, you can upgrade your replication instances to it. There are two kinds of upgrades: major version upgrades and minor version upgrades. Minor upgrades helps maintain a secure and stable DMS with minimal impact on the replication. For this reason, we recommend that your automatic minor upgrade is enabled. Minor version upgrades only occur automatically if a minor upgrade replaces an unsafe version, such as a minor upgrade that contains bug fixes for a previous version.

## Response

resource "aws_dms_replication_instance" "example" { engine_version = "3.1.4" replication_instance_class = "dms.t2.micro" replication_instance_id = "example" + auto_minor_version_upgrade = true }
