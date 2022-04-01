You can control how comment content are moderated.

#### Local (Default)

Offline content moderator that look for bad words and apply policy to comments. You can set bad words and policy in admin portal. There is no configuration required in appsettings.json

#### Azure Content Moderator

Powered by AI, use Azure Cognitive Services to filter bad words in comments. When this settings has value, the blog will use Azure instead of local offline moderator.

```json
"AzureContentModerator": {
  "Endpoint": "<Your Azure Content Moderator endpoint>",
  "OcpApimSubscriptionKey": "<Your Azure Content Moderator key>"
}
```