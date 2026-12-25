<a id="storage-security-azure-files-and-data-protection"></a>

# Storage Security, Azure Files and Data Protection (AZ-104 Week 7)

> A hands-on Azure lab where I explored how to secure a storage account, control access to it and recover a deleted file from Azure Files.

---

<a id="table-of-contents"></a>

## Table of Contents

- [Why I Built This Lab](#why-i-built-this-lab)
- [What I Wanted to Learn](#what-i-wanted-to-learn)
- [Lab Environment](#lab-environment)
- [Architecture](#architecture)
- [Implementation](#implementation)
  - [Step 1 - Review storage account security](#step-1)
  - [Step 2 - Assign a Blob data role](#step-2)
  - [Step 3 - Restrict network access](#step-3)
  - [Step 4 - Test access](#step-4)
  - [Step 5 - Create a file share](#step-5)
  - [Step 6 - Recover a deleted file](#step-6)
  - [Step 7 - Review identity-based access](#step-7)
  - [Step 8 - Review Defender for Storage](#step-8)
  - [Step 9 - Compare service and private endpoints](#step-9)
  - [Step 10 - Work through incident INC-007](#step-10)
- [Challenges During the Lab](#challenges-during-the-lab)
- [Key Takeaways](#key-takeaways)
- [Skills Practiced](#skills-practiced)

---

<a id="why-i-built-this-lab"></a>

## Why I Built This Lab

I work as a Service Desk Analyst and I am studying for AZ-104. I want to move into a Cloud Engineer role. This week was about what happens after you create a storage account: who can reach it, what they can do and how you get data back.

The goal was simple:

> Secure the storage, control who gets in and prove I can recover a deleted file.

<a id="what-i-wanted-to-learn"></a>

## What I Wanted to Learn

- Which security settings matter on a storage account
- How Azure RBAC works for Blob Storage data
- How to limit network access to a storage account
- The difference between service endpoints and private endpoints
- How Azure Files snapshots help with recovery
- What identity-based access to Azure Files needs
- What Defender for Storage does and what affects its cost

<a id="lab-environment"></a>

## Lab Environment

| Component | Configuration |
|---|---|
| Platform | `Microsoft Azure` |
| Region | `UK South` |
| Resource group | `rg-az104-lab-uksouth` |
| Storage account | `saukwest00111` |
| Virtual network | `vnet-az104-lab` |
| Subnet | `snet-management` |
| Subnet address range | `10.10.1.0/24` |
| Service endpoint | `Microsoft.Storage` |
| File share | `share-docs` (SMB Classic) |
| Test file | `week7-test-document.txt` |

<a id="architecture"></a>

## Architecture

```text
My public IP (allowed)          vnet-az104-lab
         |                      └── snet-management (10.10.1.0/24)
         |                               |
         |                     Microsoft.Storage service endpoint
         |                               |
         v                               v
      saukwest00111 (network access: selected networks)
      ├── Blob Storage
      └── Azure Files
          └── share-docs
```

The storage account is limited to selected networks. My public IP was added, and the subnet has the storage service endpoint enabled.

<a id="implementation"></a>

## Implementation

<a id="step-1"></a>

### Step 1 - Review storage account security

I reviewed the security settings against what I intended: secure transfer on, TLS 1.2 as the minimum and anonymous blob access off. I also checked encryption and kept Microsoft-managed keys.

**Screenshot**

![Storage account security settings](./REPLACE-01-security-settings.png)

**Why This Matters**

Storage should not be public unless there is a clear business need. I only looked at customer-managed keys and Key Vault in theory.

---

<a id="step-2"></a>

### Step 2 - Assign a Blob data role

I assigned `Storage Blob Data Contributor` through a security group. This role allows reading, uploading, changing and deleting blob data.

**Screenshot**

![Blob RBAC role assignment](./REPLACE-02-blob-role-assignment.png)

**What I Learned**

Managing a storage account and accessing its data are different permissions. The Owner role does not include blob data actions by itself, although it can read the account keys.

---

<a id="step-3"></a>

### Step 3 - Restrict network access

I set the storage account to allow selected networks and added my current public IP. I also enabled the `Microsoft.Storage` service endpoint on `snet-management`.

**Screenshot**

![Storage firewall and permitted networks](./REPLACE-03-storage-firewall.png)

**Key Detail**

A service endpoint on a subnet does not grant access on its own. The storage firewall also needs a network rule for that subnet.

---

<a id="step-4"></a>

### Step 4 - Test access

I tested from my normal connection and from a mobile hotspot. An anonymous blob URL returned this error code:

```text
PublicAccessNotPermitted
```

**Screenshot**

![Anonymous blob access error](./REPLACE-04-anonymous-access-test.png)

**Observation**

This showed that anonymous access was disabled. It did not prove the firewall was working, and I did not record a definitive authenticated test from a blocked network.

---

<a id="step-5"></a>

### Step 5 - Create a file share

I created an SMB file share called `share-docs`. I then uploaded a made-up test file called `week7-test-document.txt`.

**Screenshot**

![Azure Files share overview](./REPLACE-05-file-share.png)

**Key Detail**

I used synthetic data, so no real information was involved.

---

<a id="step-6"></a>

### Step 6 - Recover a deleted file

I took a snapshot of the share and then deleted the test file. I recovered the file from the snapshot.

**Screenshot**

![Share snapshot list](./REPLACE-06-snapshot-list.png)

![Recovered test file](./REPLACE-07-recovered-file.png)

**Result**

The recovery worked. A share snapshot is a read-only, point-in-time copy that can help after accidental deletion or changes.

---

<a id="step-7"></a>

### Step 7 - Review identity-based access

I reviewed AD DS, Microsoft Entra Domain Services and Microsoft Entra Kerberos as identity sources. I then assigned `Storage File Data SMB Share Contributor` to my user account at the `share-docs` scope.

**Screenshot**

![SMB share role assignment](./REPLACE-08-smb-role-assignment.png)

**Key Detail**

The role alone does not set up SMB authentication. I did not enable Entra Kerberos or map a drive, because my test laptop is managed by my employer and belongs to a different identity environment.

---

<a id="step-8"></a>

### Step 8 - Review Defender for Storage

I reviewed Defender for Storage, which adds security monitoring and threat detection. I turned the plan on by accident and then switched it off.

**Screenshot**

![Defender for Storage switched off](./REPLACE-09-defender-off.png)

**What I Learned**

Security plans can add charges. I need to check what I am enabling before I save.

---

<a id="step-9"></a>

### Step 9 - Compare service and private endpoints

I compared the two options and did not deploy a private endpoint. A service endpoint lets a chosen subnet reach the service's public endpoint, while a private endpoint gives the service a private IP in the virtual network.

**Screenshot**

![No private endpoint deployed](./REPLACE-10-private-endpoints.png)

**Why This Matters**

Private endpoints have extra charges. The service endpoint was enough for what I wanted to learn here.

---

<a id="step-10"></a>

### Step 10 - Work through incident INC-007

This was a scenario from my study roadmap, not a fault I reproduced. An application gets an HTTP 403 `AuthorizationFailure` after firewall rules are added, because its subnet is not permitted.

**Screenshot**

No screenshot, as this was a paper exercise.

**What I Learned**

I would check the firewall rules, the application's network path, the service endpoint and data roles. The fix here is to permit the application's subnet, and to test firewall changes outside production first.

<a id="challenges-during-the-lab"></a>

## Challenges During the Lab

- The anonymous access error could easily be mistaken for proof that the firewall worked.
- My hotspot test did not give me definitive evidence either way.
- I could not safely test identity-based SMB access from an employer-managed laptop.
- I enabled the Defender for Storage plan by accident and had to switch it off.

These showed me that I need to know exactly what each test proves.

<a id="key-takeaways"></a>

## Key Takeaways

This lab was about layers of access and protection.

The biggest lessons I took away were:

- Management permissions and data permissions are different.
- Firewall rules, anonymous access and authentication are separate controls.
- Share-level roles and file-level permissions are separate layers.
- Snapshots are a practical way to recover files.
- Cost is part of every security decision.

<a id="skills-practiced"></a>

## Skills Practiced

<a id="storage-security"></a>

### Storage Security

- Reviewing storage account security settings
- Reviewing encryption key options

<a id="networking"></a>

### Networking

- Restricting storage to selected networks
- Enabling a service endpoint
- Comparing service and private endpoints

<a id="identity-and-access"></a>

### Identity and Access

- Assigning Blob and Azure Files data roles
- Reviewing identity sources for Azure Files

<a id="data-protection"></a>

### Data Protection

- Creating a file share snapshot
- Recovering a deleted file

<a id="troubleshooting-and-cost-control"></a>

### Troubleshooting and Cost Control

- Interpreting access test results
- Working through a 403 scenario
- Switching off an unwanted paid plan
