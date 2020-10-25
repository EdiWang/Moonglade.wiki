The security headers for Moonglade are controlled at web server level, not from ASP.NET Core kestrel. Because:

- Different users have different security policies, I can not hard code it into `startup.cs`
- Web server like IIS, Nginx or LB, WAF can provide much richer and flexibility to set security headers