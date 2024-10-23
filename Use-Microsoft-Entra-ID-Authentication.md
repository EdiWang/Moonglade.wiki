- Register an App in **Microsoft Entra ID**
- Set Redirection URI to `https://<your.domain>/signin-oidc` (For local debugging, also add URL to `https://localhost:35996/signin-oidc`)
- Check `ID Tokens` checkbox under the 'Authentication' page in Azure Portal.
- Copy `appId` to set as `EntraID:ClientId` in `appsettings.json` file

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
