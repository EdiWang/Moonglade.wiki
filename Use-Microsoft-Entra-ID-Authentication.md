- Register an App in **Microsoft Entra ID**
- Set Redirection URI to **"https://yourdomain/signin-oidc"** (For local debugging, also add URL to https://localhost:1055/signin-oidc)
- Check `ID Tokens` checkbox under the 'Authentication' page in Azure Portal.
- Copy `appId` to set as `EntraID:ClientId` in **appsettings.[env].json** file

```json
"Authentication": {
  "Provider": "EntraID",
  "EntraID": {
    "Domain": "{YOUR-VALUE}",
    "TenantId": "{YOUR-VALUE}",
    "ClientId": "{YOUR-VALUE}"
  }
}
```
