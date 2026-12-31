# GCP Storage Bucket Configuration Modification
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Manipulation: Stored Data Manipulation (T1565.001)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gcp-storage-bucket-configuration-modification

## Description

A GCP storage bucket configuration has been modified.

## Attacker's goals

Manipulate stored data.

## Investigative actions

Check if there were any services/procedures affected by the modification. Check what other actions were taken by the identity that modified the configuration.
