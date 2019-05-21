# MSAL.NET 3.1 released

We are excited to announce that 3 weeks after MSAL.NET GA-ed, we are releasing a first incremental update bringing features you've been asking for:

- [ADFS 2019 support](#adfs-2019)
- [Asynchronous token cache serialization](#asynchronous-token-cache-serialization)
- [Interactive token acquisition on .NET Core](#net-core-now-support-interactive-authentication) (through the OS browser), including on Linux and Mac

## ADFS 2019

You can now connect directly to ADFS 2019. For this, you'll use the existing `WithAdfsAuthority` Builder method:

```CSharp
var app = PublicClientApplicationBuilder.Create(clientId)
                                        .WithAdfsAuthority("https://somesite.contoso.com/adfs/")
                                        .Build();
```

You can then use the AcquireTokenXX methods as usual.

For more details see [ADFS support](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/ADFS-support)

## Asynchronous token cache serialization

Until MSAL.NET 3.1, when you wanted to customize token cache serialization, you had to provide synchronous methods. This means that the whole process was blocked when storage was happening, which could be damageable for performance, for instance of Web Apps or Web APIs using a SQL token cache.

The `ITokenCache` interface now contains three new methods to set asynchronous callbacks: `SetAfterAccessAsync`, `SetBeforeAccessAsync`, `SetBeforeWriteAsync`

```CSharp
public interface ITokenCache 
{
 ...       
 void SetAfterAccessAsync(Func<TokenCacheNotificationArgs, Task> afterAccess);
 void SetBeforeAccessAsync(Func<TokenCacheNotificationArgs, Task> beforeAccess);
 void SetBeforeWriteAsync(Func<TokenCacheNotificationArgs, Task> beforeWrite);
 ...
}
```

## .NET Core now support interactive authentication

### User experience

Given that .NET Core does not provide a Web browser control, until MSAL.NET 3.1, the interactive token acquisition was not supported. From this version, you can now use AcquireTokenInteractive with MSAL.NET. This will
- launch a browser on the OS (it could open a new tab in an existing browser)
- the user will do the sign-in and consent (if needed) in this browser
- when the interaction is done, the browser will just display that the authentication is successful.

### How to enable it?

The code is exactly the same as if you were writing .NET Framework code, except that this is .NET Core. It used to throw a NotSupportedException, this now works with the user experience described above:

```CSharp
string[] scopes = new string["user.read"];
var app = PublicClientApplicationBuilder.Create(clientId).Build();
var accounts = await app.GetAccountsAsync();
AuthenticationResult result;
try
{
 result = await app.AcquireTokenSilent(scopes, accounts.FirstOrDefault())
             .ExecuteAsync();
}
catch(MsalUiRequiredException)
{
 result = await app.AcquireTokenInteractive(scopes)
             .ExecuteAsync();
}
```

### Error handling
As a support for this new feature, `MSALError` gets four additional strings used in MsalExceptions when things don't work as expected.

```CSharp
public static class MsalError 
{
 public const string InvalidAuthorizationUri = "invalid_authorization_uri";
 public const string LinuxXdgOpen = "linux_xdg_open_failed";
 public const string LoopbackRedirectUri = "loopback_redirect_uri";
 public const string LoopbackResponseUriMisatch = "loopback_response_uri_mismatch";
} 
```

### More to come

This is a start. In a next version to come we'll add additional customization so that you can provide URLs to have your browser navigate in case of success and failure;