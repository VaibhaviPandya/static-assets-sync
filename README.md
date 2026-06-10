# Azure Blob Image Upload Automation using Bitbucket Pipelines

## Overview

This repository contains a Bitbucket Pipeline that automatically detects newly added or modified image files in the repository and uploads them to Azure Blob Storage.

The pipeline is triggered on changes to the `main` branch and only uploads image files that have been added or modified, reducing unnecessary uploads and optimizing storage operations.

---

## Features

* Automated image upload to Azure Blob Storage
* Detects only newly added or modified files
* Supports multiple image formats:

  * JPG
  * JPEG
  * PNG
  * WEBP
* Uses Azure Service Principal authentication
* Runs automatically through Bitbucket Pipelines
* Prevents re-uploading unchanged files

---

## Workflow

1. Developer commits image files to the repository.
2. Bitbucket Pipeline is triggered on the `main` branch.
3. Pipeline authenticates with Azure using a Service Principal.
4. Git changes are analyzed between commits.
5. Added (`A`) and Modified (`M`) image files under the `images/` directory are identified.
6. Matching files are uploaded to Azure Blob Storage.
7. Existing blobs are overwritten if the file already exists.

---

## Repository Structure

```text
.
├── bitbucket-pipelines.yml
├── images/
│   ├── image1.jpg
│   ├── image2.png
│   └── image3.webp
└── README.md
```

---

## Supported File Types

The pipeline uploads the following file extensions:

```text
.jpg
.jpeg
.png
.webp
```

Files must be located inside the:

```text
images/
```

directory.

---

## Required Bitbucket Repository Variables

Configure the following Repository Variables in Bitbucket:

| Variable              | Description                       |
| --------------------- | --------------------------------- |
| AZURE_CLIENT_ID       | Azure Service Principal Client ID |
| AZURE_CLIENT_SECRET   | Azure Service Principal Secret    |
| AZURE_TENANT_ID       | Azure Tenant ID                   |
| AZURE_SUBSCRIPTION_ID | Azure Subscription ID             |
| AZURE_STORAGE_ACCOUNT | Azure Storage Account Name        |
| AZURE_CONTAINER_NAME  | Azure Blob Container Name         |

---

## Azure Prerequisites

### 1. Create a Service Principal

```bash
az ad sp create-for-rbac \
  --name bitbucket-image-upload \
  --role "Storage Blob Data Contributor"
```

### 2. Assign Storage Permissions

The Service Principal must have:

```text
Storage Blob Data Contributor
```

access on the target Storage Account.

---

## Pipeline Logic

### Detect Changed Files

```bash
git diff --name-status "$BITBUCKET_COMMIT^" "$BITBUCKET_COMMIT"
```

### Filter Image Files

```bash
grep -E '^[AM]'
```

Filters:

* Added files (A)
* Modified files (M)

### Upload to Azure Blob Storage

```bash
az storage blob upload \
  --account-name <storage-account> \
  --container-name <container-name> \
  --file <local-file> \
  --name <blob-name> \
  --overwrite true \
  --auth-mode login
```

---

## Example Upload

Repository File:

```text
images/banner.png
```

Azure Blob Path:

```text
images/banner.png
```

---

## Security Best Practices

* Store all Azure credentials as Bitbucket Repository Variables.
* Never commit secrets to source control.
* Use least-privilege access for the Service Principal.
* Rotate Service Principal secrets periodically.

---

## Benefits

* Eliminates manual uploads.
* Maintains consistency between Git and Azure Blob Storage.
* Supports automated content deployment workflows.
* Reduces operational overhead.

---

## Author

Vaibhavi Pandya

DevSecOps Engineer | Cloud Security & Automation
