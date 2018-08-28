### Getting tokens by authorization code (Web Sites)
When users login to Web applications (web sites) using Open Id connect, the web application receives an authorization code which it can redeem to acquire a token for Web APIs.

### Getting tokens by authorization code in MSAL.NET

![image](https://user-images.githubusercontent.com/13203188/37082327-3716113e-21e4-11e8-921a-31f052ccdd84.png)

The principle is exactly the same for MSAL.NET as [for ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Acquiring-tokens-with-authorization-codes-on-web-apps), and is illustrated in the active-directory-dotnet-webapp-openidconnect-v2 sample, in [Startup.Auth.cs, Lines 70 to 87](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/master/WebApp/App_Start/Startup.Auth.cs#L76-L93). ASP.NET triggers an authentication code flow because the scopes [App_Start/Startup.Auth.cs#L53](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/c2087374e849fd58b5bf75ffebef1ac0e106884d/WebApp/App_Start/Startup.Auth.cs#L53) contains `open_id`

```C#
Scope = "openid profile offline_access Mail.Read Mail.Send",
```
and the application subscribes to the notification when the authorization code get received [App_Start/Startup.Auth.cs#L67-L72](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/c2087374e849fd58b5bf75ffebef1ac0e106884d/WebApp/App_Start/Startup.Auth.cs#L67-L72)
```C#
Notifications = new OpenIdConnectAuthenticationNotifications
{
 AuthorizationCodeReceived = OnAuthorization,
 AuthenticationFailed = OnAuthenticationFailed
}
```

When this notification is processed it acquires a token from the authorization code by calling `AcquireTokenByAuthorizationCodeAsync`.

```C#
private async Task OnAuthorization(AuthorizationCodeReceivedNotification context)
{
 var code = context.Code;
 string signedInUserID = context.AuthenticationTicket.Identity.FindFirst(ClaimTypes.NameIdentifier).Value;
 TokenCache userTokenCache = new MSALSessionCache(signedInUserID,
                                                   context.OwinContext.Environment["System.Web.HttpContextBase"] as HttpContextBase).GetMsalCacheInstance();
  ConfidentialClientApplication cca = new ConfidentialClientApplication(clientId, 
                                                                        redirectUri,
                                                                        new ClientCredential(appKey), 
                                                                        userTokenCache, 
                                                                        null);
 string[] scopes = { "Mail.Read" };
 try
 {
  AuthenticationResult result = await cca.AcquireTokenByAuthorizationCodeAsync(code, scopes);
 }
 catch (Exception eee)
 {

 }
}
```

> Note that the code is usable only once to redeem a token. `AcquireTokenByAuthorizationCodeAsyncshould` should not be called several times with the same authorization code (it's explicitly prohibited by the protocol standard spec)

This very operation has the side effect of adding the token to the token cache, and therefore the controllers that will need a token later will be able to acquire a token silently, as does the SendMail() method of the [HomeController.cs#L55-L76](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/c2087374e849fd58b5bf75ffebef1ac0e106884d/WebApp/Controllers/HomeController.cs#L56-L76)

### Interesting samples using the authorization code flow
Sample | Description
------ | ------------
[active-directory-dotnet-webapp-openidconnect-v2](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2) | Web application that handles sign on via the (AAD V2) unified Azure AD and MSA endpoint, so that users can sign in using both their work/school account or Microsoft account. The sample also shows how to use MSAL to obtain a token for invoking the Microsoft Graph. 
[active-directory-dotnet-admin-restricted-scopes-v2](https://github.com/azure-samples/active-directory-dotnet-admin-restricted-scopes-v2) | An ASP.NET MVC application that shows how to use the Azure AD v2.0 endpoint to collect consent for permissions that require administrative consent. ![Topology](https://github.com/Azure-Samples/active-directory-dotnet-admin-restricted-scopes-v2/blob/master/ReadmeFiles/Topology.png)
