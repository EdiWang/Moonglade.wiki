> This wiki discuss system settings in **appsettings.[env].json**. For blog settings, please use "/admin/settings" UI.

**For production, it is strongly recommended to use Environment Variables over appsetting.json file.**

## `AppSettings` section

Key | Data Type | Description
--- | --- | ---
`Editor` | `string` | `HTML` or `Markdown`
`CacheSlidingExpirationMinutes:Post` | `int` | Time for cached posts to expire
`CacheSlidingExpirationMinutes:Page` | `int` | Time for cached pages to expire
`CacheSlidingExpirationMinutes:Image` | `int` | Time for cached image to expire
`PostAbstractWords` | `int` | How may words to show in post list abstract
`SiteMap` | `object` | `/sitemap.xml` settings