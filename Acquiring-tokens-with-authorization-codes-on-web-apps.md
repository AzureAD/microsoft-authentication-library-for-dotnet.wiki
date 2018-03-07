### Getting tokens by authorization code (Web Sites)
When users login to Web applications (web sites) using Open Id connect, the web application receives an authorization code which it can redeem to acquire a token for Web APIs.

### Getting tokens by authorization code in MSAL.NET

![image](https://user-images.githubusercontent.com/13203188/37082327-3716113e-21e4-11e8-921a-31f052ccdd84.png)

The principle is exactly the same for MSAL.NET, and is illustrated in active-directory-dotnet-webapp-openidconnect-v2, in [Startup.Auth.cs, Lines 70 to 87](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/master/WebApp/App_Start/Startup.Auth.cs#L76-L93)
