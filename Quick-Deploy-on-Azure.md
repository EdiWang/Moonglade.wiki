If you want to quickly get Moonglade running on Azure without delving into every detail, you can use the quick deployment script `./Deployment/AzureQuickDeploy.ps1` in PowerShell Core for a minimal setup.

This script will deploy Moonglade with the essential Azure resources, providing a basic starting point:

- An Azure App Service instance with a Linux Plan and Docker container
- A Storage Account for storing your blog post images
- A SQL Server for storing your blog data

## Example

```powershell
irm https://scripts.edi.wang/deploy-moonglade.ps1 | iex
```

## Example output

```
Your Moonglade will be deployed to [*********] in [West US] under Azure subscription [*********]. Please confirm before continuing.
+ Linux App Service Plan with Docker
Press [ENTER] to continue, [CTRL + C] to cancel:

Selected Azure Subscription:  *********
Creating Resource Group
Creating SQL Server
SQL Server Password: *********
Setting Firewall to Allow Azure Connection
Creating SQL Database
Creating Storage Account
Creating storage container
Creating Web App
Using Linux Plan with Docker image from 'ediwang/moonglade'.
Web App URL: https://*********.azurewebsites.net
Updating Configuration
Setting SQL Database Connection String
{
  "MoongladeDatabase": {
    "type": "SQLAzure",
    "value": null
  }
}
Adding Blob Storage Connection String
Warming up the container...
Setup is done, you should be able to run Moonglade on 'https://*********.azurewebsites.net' now, if you get a 502 error, please try restarting Moonglade from Azure App Service blade. Press [ENTER] to exit.:
```