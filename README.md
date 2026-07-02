# azure-security-posture-dashboard
Cloud Security Posture Management dashboard built on Microsoft Defender for Cloud and Microsoft Sentinel tracking secure score compliance status critical misconfigurations and security recommendations across Azure resources.

# Azure Security Posture Management Dashboard

A Cloud Security Posture Management (CSPM) implementation built on 
Microsoft Defender for Cloud and Microsoft Sentinel that continuously 
monitors security posture, tracks compliance, and surfaces critical 
misconfigurations across Azure resources.

---

## Overview

This project simulates real-world CSPM work performed by Cloud Security 
Engineers. It demonstrates how to assess cloud security posture, 
identify and remediate misconfigurations, track compliance against 
security frameworks, and visualize security findings through a 
centralized dashboard.

---

## Architecture

| Component                      | Purpose                                      |
|-------------------------------|----------------------------------------------|
| Microsoft Defender for Cloud   | CSPM engine, vulnerability assessment        |
| Microsoft Sentinel             | Centralized data and dashboard               |
| Log Analytics Workspace        | Data store for all security findings         |
| Azure Policy                   | Compliance framework enforcement             |
| Windows Server 2022 VM         | Monitored resource                           |
| Azure Storage Account          | Misconfiguration target resource             |

---

## Tools and Technologies

- Microsoft Defender for Cloud
- Microsoft Sentinel
- Microsoft Defender Portal
- Azure Policy
- KQL (Kusto Query Language)
- Azure Resource Manager

---

## What Was Implemented

### 1. Defender for Cloud Setup
- Enabled Microsoft Defender for Cloud on Azure subscription
- Activated Defender plans for Servers, Storage, 
  Key Vault and Resource Manager
- Connected Defender for Cloud data to Microsoft Sentinel

### 2. Misconfiguration Introduction
Intentionally introduced the following misconfigurations 
to simulate real-world security gaps:

| Misconfiguration                        | Severity | Resource        |
|----------------------------------------|----------|-----------------|
| RDP port open to internet               | High     | Windows VM      |
| Secure transfer disabled on storage    | High     | Storage Account |
| Blob public access enabled             | High     | Storage Account |
| Defender for Storage disabled          | Medium   | Subscription    |

### 3. Findings Review
- Reviewed Secure Score baseline before remediation
- Analyzed security recommendations by severity
- Reviewed regulatory compliance status against 
  Microsoft Cloud Security Benchmark
- Documented all critical and high severity findings

### 4. Remediation
- Removed open RDP rule from network security group
- Re-enabled secure transfer on storage account
- Disabled blob public access
- Re-enabled Defender for Storage plan
- Verified Secure Score improvement after remediation
---

## Screenshots

### Secure Score
> Screenshot of Secure Score overview showing baseline 
> and post-remediation improvement

### Security Recommendations
> Screenshot of recommendations list before remediation 
> showing critical and high severity findings

### Recommendations After Remediation
> Screenshot of recommendations list after fixing 
> misconfigurations showing score improvement

### Regulatory Compliance
> Screenshot of compliance dashboard showing pass and 
> fail status against Microsoft Cloud Security Benchmark

### Overall Activity
> Screenshot of Defender for Cloud overall activity 
> and security alerts summary

---

## Key Findings Identified

| Finding                              | Severity | Status      |
|-------------------------------------|----------|-------------|
| RDP open to internet                 | High     | Remediated  |
| Secure transfer not enforced         | High     | Remediated  |
| Blob public access enabled           | High     | Remediated  |
| Defender for Storage disabled        | Medium   | Remediated  |


---

## Key Learnings

- How Microsoft Defender for Cloud assesses cloud security posture
- How misconfigurations are detected and scored
- How to remediate common Azure security findings
- How compliance frameworks map to security controls
- How to query posture data using KQL in Microsoft Sentinel
- The relationship between secure score and security controls

---

## Compliance Frameworks Covered

- Microsoft Cloud Security Benchmark
- Azure Security Benchmark
