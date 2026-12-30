# Phase 2: Provision the AWS resources

Path: AWS Manual Onboarding Guide > Phase 2: Provision the AWS resources
Source: https://cortex-docs.paloaltonetworks.com/amazon-web-services-manual-onboarding/readme/phase-2-provision-the-aws-resources
Products: cortex-cloud
Part: 4 of 4
```json
{
"Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "AllAutomationPermissions",
            "Effect": "Allow",
            "Action": [
              "acm:UpdateCertificateOptions",
              "elasticloadbalancing:ModifyLoadBalancerAttributes",
              "rds:AddTagsToResource",
              "rds:CreateTenantDatabase",
              "rds:ModifyDBCluster",
              "rds:ModifyDBClusterSnapshotAttribute",
              "rds:ModifyDBInstance",
              "rds:ModifyDBSnapshotAttribute",
              "rds:ModifyEventSubscription",
              "rds:DescribeDBInstances",
              "s3:PutBucketAcl",
              "s3:PutBucketLogging",
              "s3:PutBucketPolicy",
              "s3:PutBucketPublicAccessBlock",
              "s3:PutBucketVersioning",
              "s3:GetBucketPolicy",
              "s3:GetBucketPublicAccessBlock",
              "s3:GetEncryptionConfiguration",
              "s3:DeleteBucketPolicy",
              "s3:PutObject",
              "s3:GetObject",
              "s3:GetBucketWebsite",
              "s3:GetBucketAcl",
              "s3:DeleteBucketWebsite",
              "s3:PutBucketOwnershipControls",
              "s3:CreateBucket",
              "s3:ListAllMyBuckets",
              "s3:DeleteBucket",
              "s3:ListBucket",
              "ec2:AuthorizeSecurityGroupIngress",
              "ec2:ModifyImageAttribute",
              "ec2:ModifyInstanceAttribute",
              "ec2:ModifyInstanceMetadataOptions",
              "ec2:ModifySnapshotAttribute",
              "ec2:RevokeSecurityGroupEgress",
              "ec2:RevokeSecurityGroupIngress",
              "ec2:CreateSecurityGroup",
              "ec2:DeleteSecurityGroup",
              "ec2:DescribeSecurityGroups",
              "ec2:DescribeInstances",
              "ec2:AuthorizeSecurityGroupEgress",
              "ec2:StartInstances",
              "ec2:StopInstances",
              "ec2:TerminateInstances",
              "ec2:RunInstances",
              "ec2:CreateTags",
              "ec2:CreateSnapshot",
              "ec2:DescribeVpcs",
              "ec2:DescribeSubnets",
              "ec2:DescribeIpamResourceDiscoveries",
              "ec2:DescribeIpamResourceDiscoveryAssociations",
              "ec2:DescribeImages",
              "ec2:CreateNetworkAcl",
              "ec2:GetIpamDiscoveredPublicAddresses",
              "ec2:ModifySubnetAttribute",
              "ec2:ModifyNetworkInterfaceAttribute",
              "ec2:DescribeRegions",
              "ec2:DescribeAddresses",
              "ec2:AllocateAddress",
              "ec2:AssociateAddress",
              "ec2:DisassociateAddress",
              "ec2:ReleaseAddress",
              "ec2:CreateImage",
              "ec2:DeregisterImage",
              "ec2:CopyImage",
              "ec2:MonitorInstances",
              "ec2:UnmonitorInstances",
              "ec2:RebootInstances",
              "ec2:DescribeInstanceStatus",
              "ec2:DescribeIamInstanceProfileAssociations",
              "ec2:GetPasswordData",
              "ec2:DescribeReservedInstances",
              "ec2:DescribeVolumes",
              "ec2:ModifyVolume",
              "ec2:CreateVolume",
              "ec2:AttachVolume",
              "ec2:DetachVolume",
              "ec2:DeleteVolume",
              "ec2:DescribeSnapshots",
              "ec2:DeleteSnapshot",
              "ec2:CopySnapshot",
              "ec2:DescribeLaunchTemplates",
              "ec2:CreateLaunchTemplate",
              "ec2:DeleteLaunchTemplate",
              "ec2:CreateFleet",
              "ec2:DeleteFleets",
              "ec2:DescribeFleets",
              "ec2:DescribeFleetInstances",
              "ec2:ModifyFleet",
              "ec2:DeleteVpc",
              "ec2:CreateVpcEndpoint",
              "ec2:DescribeInternetGateways",
              "ec2:DetachInternetGateway",
              "ec2:DeleteInternetGateway",
              "ec2:DeleteSubnet",
              "ec2:CreateNetworkAclEntry",
              "ec2:DescribeKeyPairs",
              "ec2:AllocateHosts",
              "ec2:ReleaseHosts",
              "ec2:CreateTrafficMirrorSession",
              "cloudtrail:UpdateTrail",
              "cloudtrail:StartLogging",
              "cloudtrail:DescribeTrails",
              "eks:UpdateClusterConfig",
              "eks:DescribeCluster",
              "eks:AssociateAccessPolicy",
              "eks:ListClusters",
              "eks:CreateAccessEntry",
              "eks:UpdateAccessEntry",
              "eks:TagResource",
              "ecs:UpdateClusterSettings",
              "iam:DeleteLoginProfile",
              "iam:GetAccountAuthorizationDetails",
              "iam:GetAccountPasswordPolicy",
              "iam:PassRole",
              "iam:PutUserPolicy",
              "iam:RemoveRoleFromInstanceProfile",
              "iam:UpdateAccessKey",
              "iam:UpdateAccountPasswordPolicy",
              "iam:CreateServiceLinkedRole",
              "kms:CreateGrant",
              "kms:Decrypt",
              "kms:DescribeKey",
              "kms:GenerateDataKey",
              "kms:EnableKeyRotation",
              "lambda:GetFunctionConfiguration",
              "lambda:GetFunctionUrlConfig",
              "lambda:GetPolicy",
              "lambda:InvokeFunction",
              "lambda:UpdateFunctionUrlConfig",
              "lambda:GetFunction",
              "lambda:ListFunctions",
              "lambda:ListAliases",
              "lambda:GetAccountSettings",
              "lambda:ListVersionsByFunction",
              "lambda:DeleteFunctionUrlConfig",
              "lambda:DeleteFunction",
              "lambda:CreateFunction",
              "lambda:PublishLayerVersion",
              "lambda:ListLayerVersions",
              "lambda:DeleteLayerVersion",
              "lambda:UpdateFunctionConfiguration",
              "secretsmanager:CreateSecret",
              "secretsmanager:RotateSecret",
              "secretsmanager:TagResource",
              "budgets:ViewBudget",
              "ce:GetCostAndUsage",
              "ce:GetCostForecast",
              "ssm:SendCommand",
              "ssm:ListCommands",
              "ssm:ListInventoryEntries",
              "ssm:AddTagsToResource",
              "ssm:RemoveTagsFromResource",
              "ssm:ListTagsForResource",
              "ssm:GetInventory",
              "ssm:ListAssociations",
              "ssm:DescribeAssociation",
              "ssm:ListAssociationVersions",
              "ssm:ListDocuments",
              "ssm:DescribeDocument",
              "ssm:DescribeAutomationExecutions",
              "ssm:GetAutomationExecution",
              "ssm:StartAutomationExecution",
              "ssm:StopAutomationExecution",
              "ssm:CancelCommand",
              "redshift:ModifyCluster",
              "logs:CreateLogGroup",
              "logs:TagResource",
              "logs:CreateLogStream",
              "logs:DeleteLogGroup",
              "logs:DeleteLogStream",
              "logs:FilterLogEvents",
              "logs:DescribeLogGroups",
              "logs:DescribeLogStreams",
              "logs:PutRetentionPolicy",
              "logs:DeleteRetentionPolicy",
              "logs:PutLogEvents",
              "logs:PutMetricFilter",
              "logs:DeleteMetricFilter",
              "logs:DescribeMetricFilters",
              "logs:CreateLogDelivery",
              "logs:GetLogDelivery",
              "logs:UpdateLogDelivery",
              "logs:DeleteLogDelivery",
              "logs:ListLogDeliveries",
              "firehose:TagDeliveryStream",
              "network-firewall:AssociateFirewallPolicy",
              "network-firewall:CreateFirewallPolicy",
              "network-firewall:DescribeRuleGroup",
              "network-firewall:TagResource",
              "network-firewall:DescribeFirewallPolicy",
              "network-firewall:ListFirewallPolicies",
              "network-firewall:DeleteFirewallPolicy",
              "network-firewall:UpdateFirewallPolicy",
              "network-firewall:DescribeTLSInspectionConfiguration",
              "network-firewall:UpdateFirewallPolicyChangeProtection",
              "network-firewall:CreateFirewall",
              "network-firewall:DeleteFirewall",
              "network-firewall:UpdateFirewallDeleteProtection",
              "network-firewall:DescribeFirewall",
              "network-firewall:ListFirewalls",
              "network-firewall:UpdateFirewallDescription",
              "network-firewall:UpdateSubnetChangeProtection",
              "network-firewall:AssociateSubnets",
              "network-firewall:DisassociateSubnets",
              "network-firewall:CreateRuleGroup",
              "network-firewall:DeleteRuleGroup",
              "network-firewall:ListRuleGroups",
              "network-firewall:UpdateRuleGroup",
              "network-firewall:DeleteResourcePolicy",
              "network-firewall:PutResourcePolicy",
              "network-firewall:DescribeResourcePolicy",
              "network-firewall:ListTagsForResource",
              "network-firewall:UntagResource",
              "network-firewall:DescribeLoggingConfiguration",
              "network-firewall:UpdateLoggingConfiguration"
            ],
            "Resource": "*"
          }
        ]
}
```

Important: When applying this policy, AWS may display a standard alert regarding the use of wildcards (`*`) with the `iam:PassRole` and `iam:CreateServiceLinkedRole` actions. While AWS proactively flags wildcards to encourage specificity, these permissions are safely granted when the Automation security capability is enabled to keep your environment secure.

The Automation capability pre-configures a list of integrations and associated commands to automate security issue responses. Because these commands can be utilized individually or woven into custom playbooks for dynamic issue remediation, Cortex must have the flexibility to provision service-linked roles and pass runtime roles to newly generated security resources on the fly. Since these automated remediation workloads are created dynamically in response to active threats, their exact Resource ARNs cannot be predicted or hardcoded in advance. The entire operational boundary is tightly restricted by the role's trust policy. Only Cortex, verified by your unique ExternalID and OutpostRoleArn, is permitted to trigger these automated guardrails and playbooks on your behalf.

**Data Security Posture Management**

If you enabled DSPM, add this policy to the platform role. An additional policy must be added to the scanner role, as above. Name the policy according to the following naming convention: `Cortex-DSPM-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

Note that there are 4 variables in the policy: `MTKmsAccountDSPM`, `CortexPlatformRoleName`, `CortexPlatformScannerRoleName`, `AccountId`.

Note that there are two variables in the policy, which must be replaced with the values from the identifiers file that you downloaded from Cortex (Step 1.2): `<MTKmsAccountDSPM>` and `<CortexPlatformRoleName>`. The `<AWS_AccountId>` value is the ID of the AWS account you are onboarding (or using as a "host" when onboarding an organizational unit).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      },
      "Action": [
        "rds:DeleteDBClusterSnapshot",
        "rds:DeleteDBSnapshot"
      ],
      "Resource": [
        "*"
      ],
      "Effect": "Allow"
    },
    {
      "Action": [
        "rds:AddTagsToResource",
        "rds:CreateDBClusterSnapshot",
        "rds:CreateDBSnapshot",
        "rds:DescribeExportTasks",
        "rds:DescribeDBInstances",
        "rds:DescribeDBClusters",
        "rds:DescribeDBClusterSnapshots",
        "rds:DescribeDBSnapshots",
        "rds:StartExportTask"
      ],
      "Resource": [
        "*"
      ],
      "Effect": "Allow"
    },
    {
      "Action": [
        "s3:PutObject",
        "s3:ListBucket",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::cortex-artifact*",
        "arn:aws:s3:::cortex-artifact*/*"
      ],
      "Effect": "Allow"
    },
    {
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:GetObjectAcl"
      ],
      "Resource": [
        "arn:aws:s3:::*"
      ],
      "Effect": "Allow"
    },
    {
      "Sid": "DescribeAndGenerateKeyWithoutPlaintext",
      "Effect": "Allow",
      "Action": [
        "kms:DescribeKey",
        "kms:GenerateDataKeyWithoutPlaintext"
      ],
      "Resource": [
        "arn:aws:kms:*:<MTKmsAccountDSPM>:key/*"
      ]
    },
    {
      "Sid": "TargetKeyGrant",
      "Effect": "Allow",
      "Action": [
        "kms:CreateGrant"
      ],
      "Resource": [
        "arn:aws:kms:*:*:key/*"
      ],
      "Condition": {
        "Bool": {
          "kms:GrantIsForAWSResource": "true"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:PassRole"
      ],
      "Resource": [
        "<CortexPlatformRoleARN>/*"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "rds.amazonaws.com"
        }
      }
    },
    {
      "Sid": "DynamoDBAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeTable"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:<AWS_AccountId>:table/*"
      ]
    },
    {
      "Sid": "CloudWatchAccess",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:GetMetricStatistics"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "RedshiftScopedAccess",
      "Effect": "Allow",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      },
      "Action": [
        "redshift-serverless:DeleteResourcePolicy",
        "redshift-serverless:GetResourcePolicy",
        "redshift-serverless:PutResourcePolicy",
        "redshift:DeleteClusterSnapshot"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "RedshiftUnscopedAccess",
      "Effect": "Allow",
      "Action": [
        "redshift:DescribeClusters",
        "redshift:DescribeClusterSnapshots",
        "redshift:CreateClusterSnapshot",
        "redshift:CreateTags"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
```
