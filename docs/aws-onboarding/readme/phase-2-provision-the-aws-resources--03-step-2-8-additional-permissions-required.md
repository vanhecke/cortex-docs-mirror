# Phase 2: Provision the AWS resources

Path: AWS Manual Onboarding Guide > Phase 2: Provision the AWS resources
Source: https://cortex-docs.paloaltonetworks.com/amazon-web-services-manual-onboarding/readme/phase-2-provision-the-aws-resources
Products: cortex-cloud
Part: 3 of 4
### Step 2.8: Additional Permissions (Required)

Additional IAM permissions need to be granted to both the scanner and platform roles in accordance with the security capabilities and features that you enabled in the AWS onboarding wizard in Cortex (Phase 1).

#### Scanner role related permissions

**Serverless scanning**

If you enabled serverless scanning, these policies need to be added to the scanner role:

```json
{
  "Sid": "LAMBDAAccessSid",
  "Effect": "Allow",
  "Action": [
    "lambda:GetFunction",
    "lambda:GetFunctionConfiguration",
    "lambda:GetLayerVersion"
  ],
  "Resource": "*"
}
```

**Registry scanning**

If you enabled registry scanning, these policies need to be added to the scanner role:

```json
{
  "Sid": "ECRAccessSid",
  "Effect": "Allow",
  "Action": [
    "ecr:BatchGetImage",
    "ecr:GetAuthorizationToken",
    "ecr:GetDownloadUrlForLayer"
  ],
  "Resource": "*"
}
```

**Data Security Posture Management (DSPM)**

If you enabled DSPM, this policy must be added to the scanner role. An additional policy must be added to the platform role. Name the policy according to the following naming convention: `Cortex-DSPM-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

Note that there are two variables in the policy, which must be replaced with the values from the identifiers file that you downloaded from Cortex ([Step 1.2](phase-1-create-aws-cloud-instance-in-cortex.md)): `<MTKmsAccountDSPM>`, and `<CortexPlatformScannerRoleARN>`. The `<AWS_AccountId>` value is the ID of the AWS account you are onboarding (or using as a "host" when onboarding an organizational unit).

> **Note:** **Note:** Enabling DSPM also requires a second trust-policy statement on the Cortex Platform Role itself (see [Step 2.2](#step-2.2-create-the-cortex-platform-role)), which allows the `export.rds.amazonaws.com` service principal to assume the role for RDS snapshot export.

```json
{
    "Version": "2012-10-17",
    "Statement": [
{
    "Action": [
"s3:ListBucket",
"s3:GetObject",
"s3:GetBucketLocation",
"s3:GetObjectAttributes"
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
"s3:GetObject"
    ],
    "Resource": [
"*"
    ],
    "Effect": "Allow"
},
{
    "Action": [
"kms:DescribeKey",
"kms:Decrypt"
    ],
    "Resource": [
"*"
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
    "Effect": "Allow",
    "Action": [
"iam:PassRole"
      ],
      "Resource": [
  "<CortexPlatformScannerRoleARN>*"
      ]
},
{
    "Sid": "DynamoDBAccess",
    "Effect": "Allow",
    "Action": [
"dynamodb:DescribeTable",
"dynamodb:Scan"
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
}
    ]
}
```

**Kubernetes security**

If you enabled Kubernetes security, add this policy to the platform role. Name the policy according to the following naming convention: `Cortex-K8s-Security-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

This policy contains 5 EKS access-entry statements that let Cortex manage its own EKS access entries without touching anyone else's: it can verify, create, tag, associate a read-only admin-view policy to, and delete only the access entries it created (scoped via the `managed_by: paloaltonetworks` tag).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "VerifyPolicyPropagation",
      "Effect": "Allow",
      "Action": [
        "eks:ListAssociatedAccessPolicies"
      ],
      "Resource": "arn:aws:eks:*:<AWS_AccountId>:access-entry/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "CreateAccessEntry",
      "Effect": "Allow",
      "Action": [
        "eks:CreateAccessEntry"
      ],
      "Resource": "arn:aws:eks:*:<AWS_AccountId>:cluster/*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "TagAccessEntry",
      "Effect": "Allow",
      "Action": [
        "eks:TagResource"
      ],
      "Resource": "arn:aws:eks:*:<AWS_AccountId>:access-entry/*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "AssociateAccessPolicy",
      "Effect": "Allow",
      "Action": [
        "eks:AssociateAccessPolicy"
      ],
      "Resource": "arn:aws:eks:*:<AWS_AccountId>:access-entry/*",
      "Condition": {
        "StringEquals": {
          "eks:policyArn": "arn:aws:eks::aws:cluster-access-policy/AmazonEKSAdminViewPolicy",
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "DeleteOwnedEntries",
      "Effect": "Allow",
      "Action": [
        "eks:DeleteAccessEntry"
      ],
      "Resource": "arn:aws:eks:*:<AWS_AccountId>:access-entry/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    }
  ]
}
```

#### Platform Role Related Permissions

**Agentless disk scanning**

If you enabled agentless disk scanning, add this policy to the platform role. Name the policy according to the following naming convention: `Cortex-ADS-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

Note that there are two variables in the policy, which must be replaced with the values from the identifiers file that you downloaded from Cortex (Step 1.2): `<OutpostAccountId>`, `<KmsAccountADS>`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ModifySnapshotAttribute",
      "Effect": "Allow",
      "Action": [
        "ec2:ModifySnapshotAttribute"
      ],
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:Add/UserId": "<OutpostAccountId>",
          "ec2:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "DeleteSnapshot",
      "Effect": "Allow",
      "Action": [
        "ec2:DeleteSnapshot"
      ],
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "TagSnapshot",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateTags"
      ],
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:CreateAction": [
            "CreateSnapshot",
            "CopySnapshot",
            "CreateSnapshots",
            "CopyImage"
          ]
        }
      }
    },
    {
      "Sid": "CreateSnapshotAccessVolume",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot"
      ],
      "Resource": [
        "arn:aws:ec2:*:*:volume/*"
      ]
    },
    {
      "Sid": "CreateSnapshot",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      },
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ]
    },
    {
      "Sid": "CopySnapshotSource",
      "Effect": "Allow",
      "Action": [
        "ec2:CopySnapshot"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managed_by": "paloaltonetworks"
        }
      },
      "Resource": [
        "arn:aws:ec2:*::snapshot/snap-*"
      ]
    },
    {
      "Sid": "CopySnapshotDestination",
      "Effect": "Allow",
      "Action": [
        "ec2:CopySnapshot"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      },
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ]
    },
    {
      "Sid": "DescribeSnapshots",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSnapshots"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DescribeAndGenerateKeyWithoutPlaintext",
      "Effect": "Allow",
      "Action": [
        "kms:DescribeKey",
        "kms:GenerateDataKeyWithoutPlaintext"
      ],
      "Resource": [
        "arn:aws:kms:*:<KmsAccountADS>:key/*"
      ],
      "Condition": {
        "StringLike": {
          "kms:ViaService": "ec2.*.amazonaws.com"
        }
      }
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
        "StringLike": {
          "kms:ViaService": "ec2.*.amazonaws.com"
        },
        "Bool": {
          "kms:GrantIsForAWSResource": "true"
        },
        "ForAllValues:StringEquals": {
          "kms:GrantOperations": [
            "Decrypt",
            "Encrypt"
          ]
        }
      }
    },
    {
      "Sid": "ScanningKeyGrant",
      "Effect": "Allow",
      "Action": [
        "kms:CreateGrant"
      ],
      "Resource": [
        "arn:aws:kms:*:<KmsAccountADS>:key/*"
      ],
      "Condition": {
        "StringLike": {
          "kms:ViaService": "ec2.*.amazonaws.com"
        },
        "Bool": {
          "kms:GrantIsForAWSResource": "true"
        },
        "ForAllValues:StringEquals": {
          "kms:GrantOperations": [
            "Encrypt"
          ]
        }
      }
    },
    {
      "Sid": "CreateSnapshotsAccessInstanceAndVolume",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshots"
      ],
      "Resource": [
        "arn:aws:ec2:*:*:instance/*",
        "arn:aws:ec2:*:*:volume/*"
      ]
    },
    {
      "Sid": "CreateSnapshotsAccessSnapshot",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshots"
      ],
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "CopyImageAccessImage",
      "Effect": "Allow",
      "Action": [
        "ec2:CopyImage"
      ],
      "Resource": [
        "arn:aws:ec2:*::image/*"
      ]
    },
    {
      "Sid": "CopyImageAccessSnapshot",
      "Effect": "Allow",
      "Action": [
        "ec2:CopyImage"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      },
      "Resource": [
        "arn:aws:ec2:*::snapshot/*"
      ]
    },
    {
      "Sid": "DescribeImages",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeImages"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DeregisterImage",
      "Effect": "Allow",
      "Action": [
        "ec2:DeregisterImage"
      ],
      "Resource": [
        "arn:aws:ec2:*::image/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/managed_by": "paloaltonetworks"
        }
      }
    },
    {
      "Sid": "TagImages",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateTags"
      ],
      "Resource": [
        "arn:aws:ec2:*::image/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:CreateAction": [
            "CopyImage"
          ],
          "aws:RequestTag/managed_by": "paloaltonetworks"
        }
      }
    }
  ]
}
```

**Automation**

If you enabled automation, this policy must be added to the platform role. Name the policy according to the following naming convention: `Cortex-Automation-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

