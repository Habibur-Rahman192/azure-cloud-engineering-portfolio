<a id="azure-storage-blob-access-and-redundancy"></a>

# Azure Storage, Blob Access and Redundancy (AZ-104 Week 6)

> A hands-on Azure lab where I explored blob access tiers, versioning, SAS tokens, stored access policies, redundancy options and AzCopy in a UK South storage account.

---

<a id="table-of-contents"></a>

## Table of Contents

* [Why I Built This Lab](#why-i-built-this-lab)
* [What I Wanted to Learn](#what-i-wanted-to-learn)
* [Lab Environment](#lab-environment)
* [Architecture](#architecture)
* [Implementation](#implementation)

  * [Step 1 - Estimate the Storage Cost](#step-1---estimate-the-storage-cost)
  * [Step 2 - Check RBAC on the Storage Account](#step-2---check-rbac-on-the-storage-account)
  * [Step 3 - Upload a Test File to the docs Container](#step-3---upload-a-test-file-to-the-docs-container)
  * [Step 4 - Confirm Anonymous Access Is Blocked](#step-4---confirm-anonymous-access-is-blocked)
  * [Step 5 - Change the Access Tier](#step-5---change-the-access-tier)
  * [Step 6 - Review Soft Delete and Versioning](#step-6---review-soft-delete-and-versioning)
  * [Step 7 - Create a Stored Access Policy](#step-7---create-a-stored-access-policy)
  * [Step 8 - Try a Container SAS URL](#step-8---try-a-container-sas-url)
  * [Step 9 - Generate a Blob SAS with the Policy](#step-9---generate-a-blob-sas-with-the-policy)
  * [Step 10 - Test the SAS URL](#step-10---test-the-sas-url)
  * [Step 11 - Revoke Access by Editing the Policy](#step-11---revoke-access-by-editing-the-policy)
  * [Step 12 - Copy Files with AzCopy](#step-12---copy-files-with-azcopy)
  * [Step 13 - Compare Redundancy Options](#step-13---compare-redundancy-options)
  * [Step 14 - Check Object Replication](#step-14---check-object-replication)
  * [Step 15 - Review Access Keys](#step-15---review-access-keys)
* [Challenges During the Lab](#challenges-during-the-lab)
* [Key Takeaways](#key-takeaways)
* [Skills Practiced](#skills-practiced)

---

<a id="why-i-built-this-lab"></a>

## Why I Built This Lab

Storage is one of the areas I wanted to get hands-on with, not just read about.

I wanted to see how Azure decides who can reach a blob, and what happens when that access is changed or taken away. I also wanted to try the command line side with AzCopy, and to look at the redundancy options for a storage account. Some of it did not work first time, and I had to read the errors to find out why.

The goal was simple:

> Control who can reach a blob and for how long, then change that access and see what happens.

<a id="what-i-wanted-to-learn"></a>

## What I Wanted to Learn

* How a storage account, container and blob fit together
* What changing a blob from the Hot tier to the Cool tier looks like
* How soft delete and blob versioning are set up
* The difference between Azure RBAC, SAS tokens, stored access policies and access keys
* How to end access to a SAS URL after it has been created
* How the redundancy options (LRS, ZRS, GRS and GZRS) are presented
* How to copy files into a container with AzCopy
* How to keep an eye on storage cost

<a id="lab-environment"></a>

## Lab Environment

|Component|Configuration|
|-|-|
|Region|`UK South`|
|Storage account|`staz104lab123456`|
|Container|`docs`|
|Test blob|`Confidential data.txt`|
|Portal authentication method|`Access key`|
|RBAC roles on the account|`Owner` (inherited), `Storage Blob Data Contributor` (assigned at the storage account through a group)|
|Pricing estimate|`Block Blob Storage`, `Standard`, `General Purpose V2`, `Flat Namespace`, `Hot`, `LRS`, `1000 GB`|
|Data protection|Soft delete for blobs and containers, versioning with versions deleted after `3` days|
|Stored access policy|`sap-read-1h` (permissions `rl`, `10:30:00` to `11:30:00` on `12/12/2026`)|
|Local source folder|`06-storage-blob-redundancy`|
|Tools|Azure portal, Azure Pricing Calculator, PowerShell, AzCopy|

<a id="architecture"></a>

## Architecture

```text
Storage account: staz104lab123456 (UK South)

+------------------------------------------------+
| Container: docs                                |
|   Confidential data.txt (Cool tier)            |
|                                                |
| Data protection: soft delete, versioning       |
| Access methods: RBAC, SAS, access policy, keys |
+------------------------------------------------+
   ^                    ^                    ^
   |                    |                    |
Browser, no token   Browser, blob SAS    PowerShell + AzCopy
(blocked)           (policy sap-read-1h) (container SAS URL)
```

I tested the same blob in three ways: with no token, with a blob SAS linked to a stored access policy, and with AzCopy using a container SAS URL.

<a id="implementation"></a>

## Implementation

<a id="step-1"></a>

### Step 1 - Estimate the Storage Cost

I used the Azure Pricing Calculator to price a storage account in UK South. I chose Block Blob Storage, Standard performance, General Purpose V2, Flat Namespace, Hot tier and LRS, with 1000 GB on pay as you go.

**Screenshot**

![Pricing calculator estimate for Hot LRS storage in UK South](./01pricing-calculator-storage-lrs-uk-south.png)

**Observation**

The Storage Accounts line shows £15.58 monthly and £186.95 annually. This is an estimate for 1000 GB. My lab account only holds test files.

---

<a id="step-2"></a>

### Step 2 - Check RBAC on the Storage Account

I opened Access Control (IAM) on the storage account and checked the role assignments that apply to my user. I wanted to understand which roles let me manage the account and which let me work with the data inside it.

**Screenshot**

![Role assignments for my user on the storage account](./02iam-storage-blob-data-contributor.png)

**What I Learned**

There are three assignments. Owner is inherited from the subscription and from a management group. The third is a Storage Blob Data Contributor role assigned at this resource through a group, and the names are cut off in the screenshot.

Owner manages the account itself, such as its settings and keys. It is not a data role. Storage Blob Data Contributor is the data role. It allows read, write and delete on containers and blobs when I sign in with Microsoft Entra ID. I did not need it for the steps in this lab. The portal was using the access key (see Step 3), and the SAS URL and the AzCopy upload used SAS. I would need it to browse the blobs with my Entra account instead of the key.

---

<a id="step-3"></a>

### Step 3 - Upload a Test File to the docs Container

A container holds blobs, a bit like a folder holds files. I opened the `docs` container and uploaded `Confidential data.txt`, a small text file. The portal was using the access key as its authentication method, and it offered a link to switch to my Microsoft Entra user account instead.

**Screenshot**

![The docs container with the test file listed](./03docs-container-test-file-uploaded.png)

**Result**

The blob is listed as a Block blob with tier Hot (Inferred) and lease state Available. Its size shows as 0, and it was last modified on 12/12/2026 at 10:23:26.

---

<a id="step-4"></a>

### Step 4 - Confirm Anonymous Access Is Blocked

I wanted to be sure the file was private by default. I opened the plain blob URL in a browser with no token.

**Screenshot**

![Browser error showing public access is not permitted](./04anonymous-access-denied.png)

**Result**

The request failed with `PublicAccessNotPermitted`. The message says public access is not permitted on this storage account, so the block is set at account level.

---

<a id="step-5"></a>

### Step 5 - Change the Access Tier

Hot is meant for data that is used often. Cool costs less to store, but it is meant for data that is read less often. I selected the blob and used Change tier to move it from Hot to Cool.

**Screenshot**

![Change tier panel with Cool selected](./05change-tier-hot-to-cool.png)

**Why This Matters**

The portal warns that changing the access tier may result in additional charges. Choosing a tier is a cost decision as well as a technical one. The Versions tab in Step 6 shows the blob in the Cool tier afterwards.

---

<a id="step-6"></a>

### Step 6 - Review Soft Delete and Versioning

On the Data protection page, soft delete for blobs and containers is turned on. Soft delete keeps deleted items for a set period so they can be recovered. Versioning is also turned on, and it keeps earlier versions of a blob when it is overwritten. I set versions to be deleted after 3 days so old versions do not build up and cost money. I then opened the Versions tab on the blob.

**Screenshot**

![Data protection page with versioning enabled](./06blob-versioning-enabled.png)

![Versions tab for the blob](./07blob-versions-view.png)

**Observation**

The Versions tab lists one version, created at 10:23:26 am, in the Cool tier. The page text says every write to a blob creates a new version, so the retention setting affects cost.

---

<a id="step-7"></a>

### Step 7 - Create a Stored Access Policy

A stored access policy keeps the permissions and the start and expiry times in one place on the container. Any SAS that points to it takes its settings from the policy, so I can change or end access later by editing the policy. On the `docs` container I opened Access policy and used a policy called `sap-read-1h`.

**Screenshot**

![Stored access policy sap-read-1h on the docs container](./08stored-access-policy-sap-read-1h.png)

**Key Detail**

The policy has permissions `rl` (read and list). It starts at 10:30:00 am and expires at 11:30:00 am on 12/12/2026. It is set on the container, not on a single blob.

---

<a id="step-8"></a>

### Step 8 - Try a Container SAS URL

I tried a SAS URL for the `docs` container that used `si=sap-read-1h` and `sr=c`.

**Screenshot**

![Container SAS URL returning an authentication error](./09container-sas-signature-error-access-denied.png)

**Observation**

The request failed with `AuthenticationFailed` and "Signature did not match". The string to sign in the error listed `/blob/staz104lab123456/$root` instead of `docs`. My URL had no `restype=container&comp=list`, so Azure may have treated `docs` as a blob in the root container. I have not confirmed that. I moved on to a blob-level SAS.

---

<a id="step-9"></a>

### Step 9 - Generate a Blob SAS with the Policy

A SAS is a URL with a token that gives limited access to a blob without sharing the account key. On the blob I opened Generate SAS. I chose Key 1 as the signing key and `sap-read-1h` as the stored access policy.

**Screenshot**

![Generate SAS panel using the stored access policy](./10generate-blob-sas-with-policy.png)

**Key Detail**

The permissions and the start and expiry fields are greyed out, so they come from the policy. I used HTTPS only and left Allowed IP addresses empty. The token contains `si=sap-read-1h` and `sr=b`.

---

<a id="step-10"></a>

### Step 10 - Test the SAS URL

I opened the blob SAS URL in the browser.

**Screenshot**

![Browser showing the file content through the SAS URL](./11sas-url-works-version-2-content.png)

**Result**

The browser showed the file text: "Azure AZ-104 Storage Lab", "Version 2" and "Testing blob versioning."

---

<a id="step-11"></a>

### Step 11 - Revoke Access by Editing the Policy

I edited `sap-read-1h` and changed the expiry time to 10:31:00 on 12/12/2026. I then loaded the SAS URL again.

**Screenshot**

![Editing the policy expiry time](./12edit-policy-expiry-short.png)

![SAS URL rejected after the policy change](./13sas-expired-access-revoked.png)

**Result**

The request failed with "Signature not valid in the specified time frame". The error reports a start of 10:30:00 GMT, an expiry of 10:31:00 GMT and a current time of 10:42:19 GMT. I did not generate a new token. Changing the policy was enough to end access.

---

<a id="step-12"></a>

### Step 12 - Copy Files with AzCopy

I ran a short PowerShell script from my local lab folder. It lists the local files, then runs AzCopy. The `\*` copies the contents of the folder, and `--recursive=true` includes any subfolders. The script asks me to paste a container SAS URL, so the URL is not saved in the script.

```powershell
$Source = "C:\Github\azure-cloud-engineering-portfolio\06-storage-blob-redundancy"
$SasUrl = Read-Host "Paste your NEW container SAS URL"

Get-ChildItem $Source

azcopy copy "$Source\*" $SasUrl --recursive=true
```

**Screenshot**

![AzCopy copying two files to the container](./14azcopy-copy-to-container.png)

**Result**

The folder held `Azcopyfile.txt` (0 bytes) and `Confidential data.txt` (63 bytes). AzCopy reported 2 transfers completed, 0 failed and 63 bytes transferred.

---

<a id="step-13"></a>

### Step 13 - Compare Redundancy Options

Redundancy decides how many copies of the data Azure keeps and where. LRS keeps copies in one datacentre. ZRS spreads them across availability zones in the region. GRS copies the data to a paired region. GZRS combines zones with a second region, and the RA versions add read access to the second copy. On the Redundancy page of the storage account I opened the list to compare the options.

**Screenshot**

![Redundancy options list for the storage account](./15redundancy-options-compare.png)

**Observation**

The list shows LRS, GRS, RA-GRS and ZRS, with GZRS and RA-GZRS greyed out. The primary location is UK South. This screenshot shows the options only. It does not show a saved change.

---

<a id="step-14"></a>

### Step 14 - Check Object Replication

I opened Object replication on the storage account to see whether any replication was set up.

**Screenshot**

![Object replication page with no policies](./16object-replication-no-rules.png)

**Result**

The page shows "No replication policies found" for objects copied from this account and for objects copied into it. The page describes replication as asynchronous copying from a source account to a destination account.

---

<a id="step-15"></a>

### Step 15 - Review Access Keys

Access keys give full access to everything in the storage account, so they need careful handling. I opened Access keys to see how they are shown. I did not reveal or copy the values.

**Screenshot**

![Access keys page with values hidden](./17access-keys-not-copied.png)

**Key Detail**

Both key1 and key2 show a last rotated date of 12/12/2026. The key values and connection strings are hidden. The page advises keeping keys in a secure location such as Azure Key Vault.

---

<a id="challenges-during-the-lab"></a>

## Challenges During the Lab

* AzCopy was not recognised in PowerShell at first, so I checked the installation and the executable path.
* Signing in to AzCopy with Microsoft Entra ID did not work with my personal Microsoft account. I used a container SAS URL instead, and the Entra sign-in is still not resolved.
* The container SAS URL returned a signature mismatch error. A blob SAS linked to the stored access policy worked.
* It took time to separate what SAS tokens, stored access policies and RBAC each control.

Each of these made me slow down and read the error message before changing anything.

<a id="key-takeaways"></a>

## Key Takeaways

This lab showed me that several separate settings decide who can reach a single blob.

The biggest lessons I took away were:

* Anonymous access was blocked at account level, so a plain URL could not read the blob
* A SAS linked to a stored access policy takes its permissions and times from the policy
* Editing the policy ended access without a new token
* Owner manages the account but is not a data role, so blob data access comes from a data role such as Storage Blob Data Contributor, a SAS or the access key
* RBAC, SAS tokens and access keys are different ways to reach storage, and each needs careful handling
* Access tiers and versioning retention both affect cost
* Error messages contain useful detail, such as the string to sign and the valid time frame
* Some redundancy options were greyed out in the portal list for this account

<a id="skills-practiced"></a>

## Skills Practiced

<a id="azure-storage"></a>

### Azure Storage

* Working with a storage account, container and blob in UK South
* Changing a blob access tier
* Comparing redundancy options and checking object replication

<a id="access-management"></a>

### Access Management

* Reading Azure RBAC role assignments on a resource
* Creating a stored access policy
* Generating a blob SAS linked to a policy
* Ending SAS access by editing the policy
* Reviewing access keys without exposing them

<a id="data-protection"></a>

### Data Protection

* Reviewing soft delete settings
* Turning on blob versioning with a retention period
* Reading the blob Versions view

<a id="powershell-and-azcopy"></a>

### PowerShell and AzCopy

* Writing a short PowerShell script with a prompted SAS URL
* Copying local files to a container with AzCopy
* Reading an AzCopy job summary

<a id="troubleshooting"></a>

### Troubleshooting

* Reading authentication and time frame errors
* Working through AzCopy installation and sign-in problems

<a id="cost-awareness"></a>

### Cost Awareness

* Estimating storage cost with the Pricing Calculator
* Thinking about tier and versioning cost before leaving them on
