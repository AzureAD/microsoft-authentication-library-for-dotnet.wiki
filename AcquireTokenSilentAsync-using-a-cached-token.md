### Token are cached
Once MSAL.NET has acquired a token for a user for a Web API, it caches it. Next time the application wants a token, it should first call ``AcquireTokenSilentAsync`` to verify if an acceptable token is in the cache, and if not, call AcquireTokenAsync.

### AcquireTokenAsync don't get token from the cache
Contrary to what happens in ADAL.NET, the design of MSAL.NET is such that ``AcquireTokenAsync`` never looks at the cache. This is your responsibility as an application developer to call ``AcquireTokenSilentAsync`` first.

### Recommended call pattern
The recommanded call pattern is to first try to call ``AcquireTokenSilentAsync``, and if it fails with a ``MsalUiRequiredException``, call ``AcquireTokenAsync``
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
    ResultText.Text = await GetHttpContentWithToken(graphAPIEndpoint, result.AccessToken);
    DisplayBasicTokenInfo(result);
    this.SignOutButton.Visibility = Visibility.Visible;
}

```

For the code in context, please see the [active-directory-dotnet-desktop-msgraph-v2](https://github.com/Azure-Samples/active-directory-dotnet-desktop-msgraph-v2/blob/master/active-directory-wpf-msgraph-v2/MainWindow.xaml.cs#L45-L67) sample

