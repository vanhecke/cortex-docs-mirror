# November 2026

Path: API Ingestion > November 2026
Source: https://cortex-docs.paloaltonetworks.com/api-ingestion-releases/november-2026
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
Part: 2 of 5
**GCP**
- RIT Name: gcp-gemini-agent-platform-skill
- Service: aiplatform
- Permission Required: aiplatform.skills.list
- Asset Type ID: GCP_GEMINI_AGENT_PLATFORM_AGENT_SKILL
- Action: aiplatform.projects.locations.skills.list

**IBM Cloud**
- RIT Name: ibm-activity-tracker-route
- Service: atracker
- Permission Required: atracker.route.list
- Asset Type ID: IBM_ACTIVITY_TRACKER_ROUTE
- Action: list

**IBM Cloud**
- RIT Name: ibm-activity-tracker-route
- Service: global-search-tagging
- Permission Required: global-search-tagging.resource.read
- Asset Type ID: IBM_ACTIVITY_TRACKER_ROUTE
- Action: v2 (via ibm-resource-tags)

**IBM Cloud**
- RIT Name: ibm-activity-tracker-setting
- Service: atracker
- Permission Required: atracker.setting.get
- Asset Type ID: IBM_ACTIVITY_TRACKER_SETTING
- Action: get

**IBM Cloud**
- RIT Name: ibm-activity-tracker-target
- Service: atracker
- Permission Required: atracker.target.list
- Asset Type ID: IBM_ACTIVITY_TRACKER_TARGET
- Action: list

**IBM Cloud**
- RIT Name: ibm-activity-tracker-target
- Service: global-search-tagging
- Permission Required: global-search-tagging.resource.read
- Asset Type ID: IBM_ACTIVITY_TRACKER_TARGET
- Action: v2 (via ibm-resource-tags)

**IBM Cloud**
- RIT Name: ibm-container-registry-image
- Service: container-registry
- Permission Required: container-registry.image.list
- Asset Type ID: IBM_CONTAINER_REGISTRY_IMAGE
- Action: list

**IBM Cloud**
- RIT Name: ibm-event-streams-instance
- Service: global-search-tagging
- Permission Required: global-search-tagging.resource.read
- Asset Type ID: IBM_EVENT_STREAMS_INSTANCE
- Action: v2 (via ibm-resource-tags)

**IBM Cloud**
- RIT Name: ibm-event-streams-instance
- Service: resource-controller
- Permission Required: resource-controller.instance.retrieve
- Asset Type ID: IBM_EVENT_STREAMS_INSTANCE
- Action: retrieve

**IBM Cloud**
- RIT Name: ibm-iam-access-group
- Service: iam-access-groups
- Permission Required: iam-groups.groups.list
- Asset Type ID: IBM_IAM_ACCESS_GROUP
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-access-group-member
- Service: iam-access-groups
- Permission Required: iam-groups.groups.list
- Asset Type ID: IBM_IAM_ACCESS_GROUP_MEMBER
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-access-group-member
- Service: iam-access-groups
- Permission Required: iam-groups.members.list
- Asset Type ID: IBM_IAM_ACCESS_GROUP_MEMBER
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-identity-account-setting
- Service: iam-identity-token-api
- Permission Required: iam-identity.account.get
- Asset Type ID: IBM_IAM_ACCOUNT
- Action: getAccountSettings

**IBM Cloud**
- RIT Name: ibm-iam-policy
- Service: iam-policy-management
- Permission Required: iam.policy.read
- Asset Type ID: IBM_IAM_POLICY
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-role
- Service: iam-policy-management
- Permission Required: iam.policy.read
- Asset Type ID: IBM_IAM_ROLE
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-service-id
- Service: iam-identity-token-api
- Permission Required: iam-identity.serviceid.list
- Asset Type ID: IBM_IAM_SERVICE_ID
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-trusted-profile
- Service: iam-identity-token-api
- Permission Required: iam-identity.profile.get
- Asset Type ID: IBM_IAM_TRUSTED_PROFILE
- Action: list

**IBM Cloud**
- RIT Name: ibm-iam-user
- Service: user-management
- Permission Required: user-management.user-setting.retrieve
- Asset Type ID: IBM_IAM_USER
- Action: get

**IBM Cloud**
- RIT Name: ibm-iam-user
- Service: user-management
- Permission Required: user-management.user.retrieve
- Asset Type ID: IBM_IAM_USER
- Action: list

**IBM Cloud**
- RIT Name: ibm-key-protect-instance-policy
- Service: key-protect
- Permission Required: kms.instancepolicies.read
- Asset Type ID: IBM_KEY_PROTECT_INSTANCE_POLICY
- Action: getInstancePolicy

**IBM Cloud**
- RIT Name: ibm-key-protect-key
- Service: key-protect
- Permission Required: kms.policies.read
- Asset Type ID: IBM_KEY_PROTECT_KEY
- Action: getPolicy

**IBM Cloud**
- RIT Name: ibm-key-protect-key
- Service: key-protect
- Permission Required: kms.secrets.list
- Asset Type ID: IBM_KEY_PROTECT_KEY
- Action: getKeys

**IBM Cloud**
- RIT Name: ibm-key-protect-registration
- Service: key-protect
- Permission Required: kms.registrations.list
- Asset Type ID: IBM_KEY_PROTECT_REGISTRATION
- Action: getRegistrationsAllKeys

**IBM Cloud**
- RIT Name: ibm-kubernetes-cluster
- Service: kubernetes-containers-v1-v2
- Permission Required: containers-kubernetes.cluster.read
- Asset Type ID: IBM_KUBERNETES_CLUSTER
- Action: vpc_get_clusters

**IBM Cloud**
- RIT Name: ibm-kubernetes-worker
- Service: kubernetes-containers-v1-v2
- Permission Required: containers-kubernetes.cluster.read
- Asset Type ID: IBM_KUBERNETES_WORKER
- Action: vpc_get_workers

**IBM Cloud**
- RIT Name: ibm-mysql-deployment-info
- Service: cloud-databases-api-cloud-databases-api-v5
- Permission Required: GET /v5/:platform/deployments/:deployment_id
- Asset Type ID: IBM_MYSQL_DEPLOYMENT
- Action: getDeploymentInfo

**IBM Cloud**
- RIT Name: ibm-mysql-deployment-info
- Service: cloud-databases-api-cloud-databases-api-v5
- Permission Required: GET /v5/ibm/deployments/:deployment_id/allowlists/ip_addresses
- Asset Type ID: IBM_MYSQL_DEPLOYMENT
- Action: getAllowlist

**IBM Cloud**
- RIT Name: ibm-object-storage-bucket
- Service: cloud-object-storage
- Permission Required: cloud-object-storage.account.get_account_buckets
- Asset Type ID: IBM_CLOUD_OBJECT_STORAGE_BUCKET
- Action: ListBuckets

**IBM Cloud**
- RIT Name: ibm-object-storage-bucket
- Service: cloud-object-storage
- Permission Required: cloud-object-storage.bucket.get_cors
- Asset Type ID: IBM_CLOUD_OBJECT_STORAGE_BUCKET
- Action: GetBucketCors

**IBM Cloud**
- RIT Name: ibm-object-storage-bucket
- Service: cloud-object-storage
- Permission Required: cloud-object-storage.bucket.get_lifecycle
- Asset Type ID: IBM_CLOUD_OBJECT_STORAGE_BUCKET
- Action: GetBucketLifecycleConfiguration

**IBM Cloud**
- RIT Name: ibm-postgresql-deployment-info
- Service: cloud-databases-api-cloud-databases-api-v5
- Permission Required: GET /v5/:platform/deployments/:deployment_id
- Asset Type ID: IBM_POSTGRESQL_DEPLOYMENT
- Action: getDeploymentInfo

**IBM Cloud**
- RIT Name: ibm-postgresql-deployment-info
- Service: cloud-databases-api-cloud-databases-api-v5
- Permission Required: GET /v5/ibm/deployments/:deployment_id/allowlists/ip_addresses
- Asset Type ID: IBM_POSTGRESQL_DEPLOYMENT
- Action: getAllowlist

**IBM Cloud**
- RIT Name: ibm-resource-instances
- Service: resource-controller
- Permission Required: resource-controller.instance.retrieve
- Asset Type ID: —
- Action: list

**IBM Cloud**
- RIT Name: ibm-resource-tags
- Service: search
- Permission Required: global-search-tagging.resource.read
- Asset Type ID: —
- Action: v2

**IBM Cloud**
- RIT Name: ibm-secret-manager-secret
- Service: secrets-manager-secrets-manager-v2
- Permission Required: secrets-manager.secret-policies.get
- Asset Type ID: IBM_SECRETS_MANAGER_SECRET
- Action: —

**IBM Cloud**
- RIT Name: ibm-secret-manager-secret
- Service: secrets-manager-secrets-manager-v2
- Permission Required: secrets-manager.secrets.list
- Asset Type ID: IBM_SECRETS_MANAGER_SECRET
- Action: list

**IBM Cloud**
- RIT Name: ibm-secret-manager-secret-group
- Service: secrets-manager-secrets-manager-v2
- Permission Required: secrets-manager.secret-groups.list
- Asset Type ID: IBM_SECRETS_MANAGER_SECRET_GROUP
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc
- Service: vpc
- Permission Required: is.vpc.vpc.list
- Asset Type ID: IBM_NETWORKING_VPC
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc
- Service: vpc
- Permission Required: is.vpc.vpc.read
- Asset Type ID: IBM_NETWORKING_VPC
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-block-storage-snapshot
- Service: vpc
- Permission Required: is.snapshot.snapshot.list
- Asset Type ID: IBM_BLOCK_STORAGE_SNAPSHOT
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-block-storage-snapshot
- Service: vpc
- Permission Required: is.snapshot.snapshot.read
- Asset Type ID: IBM_BLOCK_STORAGE_SNAPSHOT
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-block-storage-volume
- Service: vpc
- Permission Required: is.volume.volume.read
- Asset Type ID: IBM_BLOCK_STORAGE_VOLUME
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-flow-log-collector
- Service: vpc
- Permission Required: is.flow-log-collector.flow-log-collector.read
- Asset Type ID: IBM_FLOW_LOG_COLLECTOR
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-loadbalancer
- Service: vpc
- Permission Required: is.load-balancer.load-balancer.view
- Asset Type ID: IBM_LOAD_BALANCER_VPC_LOAD_BALANCER
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-acl
- Service: vpc
- Permission Required: is.network-acl.network-acl.list
- Asset Type ID: IBM_NETWORKING_NETWORK_ACL
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-acl
- Service: vpc
- Permission Required: is.network-acl.network-acl.read
- Asset Type ID: IBM_NETWORKING_NETWORK_ACL
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-network-public-gateway
- Service: vpc
- Permission Required: is.public-gateway.public-gateway.list
- Asset Type ID: IBM_NETWORKING_PUBLIC_GATEWAY
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-public-gateway
- Service: vpc
- Permission Required: is.public-gateway.public-gateway.read
- Asset Type ID: IBM_NETWORKING_PUBLIC_GATEWAY
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-network-security-group
- Service: vpc
- Permission Required: is.security-group.security-group.list
- Asset Type ID: IBM_NETWORKING_SECURITY_GROUP
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-security-group
- Service: vpc
- Permission Required: is.security-group.security-group.read
- Asset Type ID: IBM_NETWORKING_SECURITY_GROUP
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-network-subnet
- Service: vpc
- Permission Required: is.subnet.subnet.list
- Asset Type ID: IBM_NETWORKING_SUBNET
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-subnet
- Service: vpc
- Permission Required: is.subnet.subnet.read
- Asset Type ID: IBM_NETWORKING_SUBNET
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-network-vpn-gateway
- Service: vpc
- Permission Required: is.vpn.vpn.list
- Asset Type ID: IBM_NETWORKING_VPN_GATEWAY
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-vpn-ike-policy
- Service: vpc
- Permission Required: is.vpn.vpn.list
- Asset Type ID: IBM_NETWORKING_VPN_IKE_POLICY
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-network-vpn-ipsec-policy
- Service: vpc
- Permission Required: is.vpn.vpn.list
- Asset Type ID: IBM_NETWORKING_VPN_IPSEC_POLICY
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-image
- Service: vpc
- Permission Required: is.image.image.list
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_IMAGE
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-image
- Service: vpc
- Permission Required: is.image.image.read
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_IMAGE
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-instance
- Service: vpc
- Permission Required: is.instance.instance.list
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_INSTANCE
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-instance
- Service: vpc
- Permission Required: is.instance.instance.read
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_INSTANCE
- Action: —

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-instance-group
- Service: vpc
- Permission Required: is.instance-group.instance-group.list
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_INSTANCE_GROUP
- Action: list

**IBM Cloud**
- RIT Name: ibm-vpc-virtual-server-instance-group
- Service: vpc
- Permission Required: is.instance-group.instance-group.read
- Asset Type ID: IBM_VIRTUAL_SERVER_VPC_INSTANCE_GROUP
- Action: —

**OCI**
- RIT Name: oci-iam-api-key
- Service: identity-domains
- Permission Required: DOMAIN_APIKEY_READ
- Asset Type ID: OCI_IAM_API_KEY
- Action: ListApiKeys

**OCI**
- RIT Name: oci-iam-api-key
- Service: identity-domains
- Permission Required: USER_INSPECT
- Asset Type ID: OCI_IAM_API_KEY
- Action: ListUsers

