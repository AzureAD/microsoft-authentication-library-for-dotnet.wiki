### Token are cached
Once MSAL.NET has acquired a user token for a Web API, it caches it. Next time the application wants a token, it should first call ``AcquireTokenSilentAsync`` to verify if an acceptable token is in the cache, and if not, call AcquireTokenAsync.

### AcquireTokenAsync don't get token from the cache
Contrary to what happens in ADAL.NET, the design of MSAL.NET is such that ``AcquireTokenAsync`` never looks at the cache. This is your responsibility as an application developer to call ``AcquireTokenSilentAsync`` first.


### Recommended call pattern in public client applications

The recommended call pattern is to first try to call ``AcquireTokenSilentAsync``, and if it fails with a ``MsalUiRequiredException``, call ``AcquireTokenAsync``

#### Recommended call pattern in public client applications with Msal 2.x

```CSharp
AuthenticationResult result = null;
var accounts = await app.GetAccountsAsync();

try
{
 result = await app.AcquireTokenSilentAsync(scopes, accounts.FirstOrDefault());
}
catch (MsalUiRequiredException ex)
{
 // A MsalUiRequiredException happened on AcquireTokenSilentAsync. 
 // This indicates you need to call AcquireTokenAsync to acquire a token
 System.Diagnostics.Debug.WriteLine($"MsalUiRequiredException: {ex.Message}");

 try
 {
    result = await app.AcquireTokenAsync(scopes);
 }
 catch (MsalException msalex)
 {
    ResultText.Text = $"Error Acquiring Token:{System.Environment.NewLine}{msalex}";
 }
}
catch (Exception ex)
{
 ResultText.Text = $"Error Acquiring Token Silently:{System.Environment.NewLine}{ex}";
 return;
}

if (result != null)
{
 string accessToken = result.AccessToken;
 // Use the token
}
```

#### Recommended call pattern in public client applications with  Msal 1.x

Previous versions of MSAL.NET were using `IUser` instead of `IAccount`. The code was the following:

```CSharp
AuthenticationResult result = null;
try
{
    result = await app.AcquireTokenSilentAsync(scopes, app.Users.FirstOrDefault());
}
catch (MsalUiRequiredException ex)
{
    // A MsalUiRequiredException happened on AcquireTokenSilentAsync. 
    // This indicates you need to call AcquireTokenAsync to acquire a token
    System.Diagnostics.Debug.WriteLine($"MsalUiRequiredException: {ex.Message}");

    try
    {
        result = await app.AcquireTokenAsync(scopes);
    }
    catch (MsalException msalex)
    {
        ResultText.Text = $"Error Acquiring Token:{System.Environment.NewLine}{msalex}";
    }
}
catch (Exception ex)
{
    ResultText.Text = $"Error Acquiring Token Silently:{System.Environment.NewLine}{ex}";
    return;
}

if (result != null)
{
    string accessToken = result.AccessToken;
    // Use the token
}

```

For the code in context, please see the [active-directory-dotnet-desktop-msgraph-v2](https://github.com/Azure-Samples/active-directory-dotnet-desktop-msgraph-v2/blob/master/active-directory-wpf-msgraph-v2/MainWindow.xaml.cs#L45-L67) sample

### Recommended call pattern in Web Apps using the Authorization Code flow to authenticate the user
For Web applications which use OpenID Connect [Authorization Code](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Acquiring-tokens-with-authorization-codes-on-web-apps) flow, the recommended pattern in the Controllers is to:
- instantiate a `ConfidentialClientApplication` with a token cache for which you would have customized the serialization [See token cache serialization for Web apps](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/token-cache-serialization#token-cache-for-a-web-app-confidential-client-application)
- Call `AcquireTokenSilentAsync`
- if this fails with a `MsalUiRequiredException`, request more scopes.

This is illustrated in the [active-directory-dotnet-webapp-openidconnect-v2](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2) sample in [HomeController, line 116-145](https://github.com/Azure-Samples/active-directory-dotnet-webapp-openidconnect-v2/blob/c2087374e849fd58b5bf75ffebef1ac0e106884d/WebApp/Controllers/HomeController.cs#L116-L145)