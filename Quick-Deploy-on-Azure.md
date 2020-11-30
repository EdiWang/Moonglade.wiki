If you just want to quickly get it running on Azure without knowing every detail. You can have a minimal deployment that use Docker Container to run on App Service (Linux) by executing the quick start deployment script in PowerShell Core:

```powershell
./Deployment/AzureAppServiceDeploy.ps1 -subscriptionName "Microsoft MVP" -regionName "East Asia" -useLinuxPlanWithDocker 1
```

Set `useLinuxPlanWithDocker` to `1` will use Docker on Linux App Service plan, it will be a ready to run deployment. Set it to `0` will only deploy infrastructure without the application code, and leave the deployment in your control.