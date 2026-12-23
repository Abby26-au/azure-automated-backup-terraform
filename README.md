# Automated Backup System on Azure

A backup system built with Terraform. It keeps old versions of files, copies data to a second region, controls storage cost, and emails a daily file count.

**Tested result:** I deleted a file and restored the correct version in 6.7 minutes, including learning the portal steps.

**Video walkthrough:** [Watch the demo on Loom](https://www.loom.com/share/70047416e33744f59dfcbe8dcc446348)

## Architecture

![Architecture diagram](images/architecture.png)

## What it does

| If this happens | This part handles it |
|---|---|
| A file is deleted or overwritten | Blob versioning |
| A version or container is deleted | Soft delete, 30 days |
| A region goes down | Geo-redundant storage (East US to West US) |
| Storage costs grow | Lifecycle policy: Cool at 30 days, Archive at 90, delete at 365 |
| Backups quietly stop | Metric alert after 24 hours with no writes |
| "Who touched this file?" | Storage logs in Log Analytics |

## Built with

Terraform (azurerm 3.x), Azure Blob Storage, Logic Apps, Azure Monitor, Log Analytics (KQL), Azure CLI, PowerShell

## Files

| File | Purpose |
|---|---|
| `main.tf` | The 12 resources |
| `variables.tf` | Input definitions |
| `outputs.tf` | Values printed after deployment |
| `terraform.tfvars.example` | Sample values. Copy it to `terraform.tfvars` and edit |
| `.gitignore` | Keeps state, plans and personal values out of Git |

## Deploy

You need Terraform, the Azure CLI, and an Azure subscription where you can assign roles.

```powershell
az login
Copy-Item terraform.tfvars.example terraform.tfvars   # then edit it
terraform init
terraform plan -out tfplan
terraform apply tfplan
```

Then open the Logic App in the portal designer and add:

1. **Recurrence:** every day at 8, in your time zone
2. **Lists blobs (V2):** folder `/documents`, Flat Listing on
3. **Send an email (V2):** body `Files in documents:` followed by this expression

```
length(body('Lists_blobs_(V2)')?['value'])
```

## Test a restore

```powershell
$sa = terraform output -raw storage_account_name
$file = "$env:TEMP\backup_test.txt"
"Version 1: good data" | Out-File $file -Encoding utf8
az storage blob upload --account-name $sa --container-name documents --name test/backup_test.txt --file $file --auth-mode login
"Version 2: bad data" | Out-File $file -Encoding utf8
az storage blob upload --account-name $sa --container-name documents --name test/backup_test.txt --file $file --auth-mode login --overwrite
```

Delete the blob, then in the portal show deleted blobs, open the **Versions** tab, and choose **Make current version** on the older one.

![Restore verified](images/05-restore-verified.png)

## Log investigation

I found three anonymous requests in the storage logs. They asked for a browser icon, not backup files, and all were blocked with 409 because public access is disabled. The source is unknown.

![Labeled log finding](images/11-log-investigation.png)

## Security choices

- Public access is off for the whole storage account
- Minimum TLS version is 1.2
- Upload access uses one data role, scoped to one storage account
- State files, plans and `terraform.tfvars` are never committed

## Known limits

- The Logic App connects with a storage access key. Use a managed identity in production.
- The alert was deployed but not tested firing.
- The lifecycle rule was enabled, but the lab didn't run long enough to see it move files.
- Azure counts a version's age from when it was first written. Keep versions longer than 30 days in production.
- `terraform plan` may show one change on the diagnostic setting, because Azure reports a disabled `Capacity` metric. Declaring it in `main.tf` is the likely fix. I haven't tested that.

## Clean up

The portal designer creates API connections that Terraform doesn't track. Remove them first. Replace `YOURNAME` with your own value.

```powershell
az resource list -g rg-backup-YOURNAME --resource-type Microsoft.Web/connections --query "[].id" -o tsv | ForEach-Object { az resource delete --ids $_ }
terraform destroy
```

This permanently deletes the storage account and every file in it.

## Author

Abby Shawkat
