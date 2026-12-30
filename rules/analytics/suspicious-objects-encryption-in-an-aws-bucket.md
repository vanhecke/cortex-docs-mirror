# Suspicious objects encryption in an AWS bucket

ID: analytics/suspicious-objects-encryption-in-an-aws-bucket
Severity: High
Type: analytics
MITRE: Data Encrypted for Impact (T1486)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Protection Tampering, Data Detection & Response

An AWS KMS key from a non-organization account was used to encrypt multiple objects in a bucket for the first time. This may indicate an attacker attempting to perform a ransomware attack against the organization's cloud environment.

## Goal

Gain monetary compensation in exchange for decryption or the decryption key. Permanently deny access to important storage objects.

## Response

Check if the external KMS service is a legit encryption service. Check if the identity performed enumeration activity to detect insecure S3 buckets, which are configured without the versioning and MFA Delete mechanisms. Detect additional buckets that were encrypted using the same external KMS service. Disable the identity from which the external service was configured. Enable versioning on every critical bucket. Enable MFA Delete on every critical bucket.
