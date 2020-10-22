WAM is experimentally available starting with MSAL 4.22.0 on UWP

## WAM value proposition

* Get the "latest" authentication experience that Windows can offer, without upgrading your app / MSAL (because WAM is updated with Windows)
* Integration with Windows' "Email and Accounts" view
* Support for Windows Hello 
* Support for Conditional Access rules involving Device Authentication 
* Better SSO capabilities than MSAL's built-in browser
* Improved stability on UWP


## WAM calling pattern 

```csharp

// 1. Configuration - read below about redirect URI
var pca = PublicClientApplicationBuilder.Create("client_id").WithBroker(true);

// 2. Token cache persistence (not required on UWP)
CacheHelper.BindCache(pca.UserTokenCache); 

// 3. GetAccounts
var accounts = await pca.GetAccountsAsync();
var accountToLogin = // choose an account or NULL

try
{
    // 4. AcquireTokenSilent 
    // Major change - if accountToLogin is null, WAM will attempt to log in the current Windows user
    var authResult = await pca.AcquireTokenSilent(new[] { "User.Read" }, accountToLogin)
                              .ExecuteAsync();
}
catch (MsalUiRequiredException) // (no change)
{
    // 5. Switch to the UI thread for next call (wasn't required before)
    await SwitchToUiThreadAsync(); // not actual code, this is different on each platform / tech

    // 6. AcquireTokenInteractive
    var authResult = await pca.AcquireTokenInteractive(new[] { "User.Read" })
                              .WithAccount(accountToLogin)  // this already exists in MSAL, but it is more important for WAM
                              .ExecuteAsync();
}

```

## 1. Configuration

The `.WithBroker` api already exists on Android and iOS, so this is a natural addition.

## Redirect Uri

The redirect URI required for WAM are below. Developer does **not need** to configure these in MSAL, however they need to add them to app registration.

### Win32 (.net classic / .net core) 

```ms-appx-web://microsoft.aad.brokerplugin/{client_id}```

### UWP

```csharp
            // returns smth like s-1-15-2-2601115387-131721061-1180486061-1362788748-631273777-3164314714-2766189824
            string sid = WebAuthenticationBroker.GetCurrentApplicationCallbackUri().Host;

            // use uppercase S
            sid = sid.Replace('s', 'S');

            // the redirect uri you need to register
            string redirectUri = $"ms-appx-web://microsoft.aad.brokerplugin/{sid}";
```

## 2. Token Cache persistence

It's important to persist MSAL's token cache (on .NET Fx and .NET Core) because MSAL will save WAM account IDs there. Without it, restarting the app means that `GetAccounts` API will miss some of the accounts. 

## 3. GetAccounts

`GetAccounts` returns accounts of users who will have previously logged in interactively. 

In addition to this, WAM is able to list the "work and school" accounts configured in Windows for Win32 apps but not for UWP apps. 

Note: Microsoft (i.e. outlook.com etc.) accounts will not be listed in Win32 nor UWP.

## 4. AcquireTokenSilent

### 4.1. If an account or login hint is supplied to AcquireTokenSilent

MSAL first tries to serve this request using its own cache. Access tokens obtained through WAM are persisted there, so the call should succeed relatively fast. If MSAL's cache does not have a valid access token, MSAL leverages WAM to obtain one. 

### 4.2. If an account / login hint is not supplied to AcquireTokenSilent

MSAL lets WAM log in the current Windows user, if possible. 

## 5. Move back to the UI thread

WAM's interactive operations generally require being on the UI thread. MSAL throws a meaningful exception when not on UI thread.

TBD: console apps, for which there is "no ui thread"

A general purpose method for getting back on the UI thread (this is what MSAL does at the moment):

- include this [class](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/blob/530d9f08b2c5f59edc2ad1dd82ca0729114e271e/src/client/Microsoft.Identity.Client/Platforms/Features/WamBroker/SyncronizationHelper.cs#L13) that makes the SyncronizationContext awaitable 

```csharp
// when on the UI thread, capture the SyncronizationContext
var syncContext = SyncronizationContext.Current;

// do some stuff, possibly moving away from the UI thread

await syncContext; // moves you back to the UI thread

// call AcquireTokenInteractive

```

## 6. AcquireTokenInteractive + WithAccount

MSAL tries to see if it can associate a WAM account to the MSAL account.  It will succeed if: 

1. the MSAL account was originally obtained via WAM (i.e. via `AcquireTokenInteractive` with picker) OR
1. WAM is able to list accounts (see `GetAccounts` paragraph for restrictions) and is able to match the given MSAL account 

Note: `WithLoginHint` can also be used, but MSAL can only associate a list-able WAM account with it, so this is discouraged.

### 6.1 Interactive without Account Picker

If you have an account, but it cannot be refreshed (e.g. password expired, tenant admin forces users to relogin, AAD detects a security anomaly etc.), then AcquireTokenInteractive looks like this:

![interactive](https://user-images.githubusercontent.com/12273384/94662498-612aa480-0300-11eb-9e3c-80909e4ddc07.png)


### 6.2 Interactive with Account Picker

If `.WithAccount` is not used, or if an associated WAM account is not found, then MSAL will display the account picker:

![account_picker](https://user-images.githubusercontent.com/12273384/94662380-37717d80-0300-11eb-9b26-299ce826eeca.png)

Note that the user has the ability to add a new account to the list, not present in Windows. 

### Prompt mapping

WAM has 2 prompts - `force` and `default`. MSAL has about 6 

- MSAL's "force_login" and "select_account" are treated as WAM.force
- no dev config means WAM.default
- for the rest throw an exception

# Open questions 

## WAM Availability ?

WAM is only available on Win10 RS3+. Currently, on unsupported systems (earlier Win, Mac and Linux on .net core), MSAL will fallback to a using a browser - this is consistent with the experience on Android / iOS. However, on mobile, users have the oportunity to install a broker, which is not the case with WAM (WAM only ships with the OS).

Controlling this fallback is awkward, especially if you want to use the system browser: 

```csarp
var pca = PublicClientApplicationBuilder.Create("client_id")
         .WithBroker(true)
         .WithUseSystemWebView(true)           // fallback only
         .WithRedirectUri("http://localhost"); // fallback only
         .Build();


```

So we have a few choices (but please read the next question as well)

Proposal 1: the fallback mechanism described above 
Proposal 2: throw an exception instead and let the developer handle it creating a new PublicClientApplication object with browser or simply telling the user that the app is not supported on this OS (for example if you know the admin requires device registration).
Proposal 3: Either proposal 1 or 2 , but also expose a helper method `IsWamAvaialble` 

## Redirect uri ?

The WAM redirect URIs are difficult to get right. If the developer does not register the correct URI, `AcquireTokenInteractive` will fail with "invalid redirect uri", with no more details. This will likely lead to an avalanche of GitHub issues :). 

MSAL can calculate the redirect URI and force developers to use it, similar to how MSAL handles mobile brokers.

```csarp
var pca = PublicClientApplicationBuilder.Create($"{client_id}")
         .WithBroker(true)
         .WithRedirectUri($"ms-appx-web://microsoft.aad.brokerplugin/{client_id}");  // not really needed by MSAL
         .Build();
```

However, this conflicts with the browser fallback proposals above, especially if you want to fallback to the system browser...

Proposal 1: no fallback 
Proposal 2:

```csarp
var pca = PublicClientApplicationBuilder.Create($"{client_id}")
         .WithBroker(true, "http://localhost") // fallback here
         .WithRedirectUri($"ms-appx-web://microsoft.aad.brokerplugin/{client_id}");  // WAM redirect URI 
         .Build();
```

Proposal 3:

```csarp
var pca = PublicClientApplicationBuilder.Create($"{client_id}")
         .WithBroker(true, $"ms-appx-web://microsoft.aad.brokerplugin/{client_id}") 
         .WithRedirectUri("http://localhost");  // fallback here
         .Build();
```

Note: possibly breaking change on mobile


Proposal 4: 

```csarp
var pca = PublicClientApplicationBuilder.Create($"{client_id}")
         .WithBroker(true) 
         .WithRedirectUri("http://localhost");  // only fallback here
         .Build();
```

## Login the current user ?

WAM has a concept of "silent login for current user". This is quite powerful, although the "current user" concept does not exist in MSAL. WAM's silent login for current user internally does the following: 

	- Figures out current Windows user
	- Tries AquireTokenSilent (using its own token cache)
	- Tries IWA (Integrated Windows Auth)

Proposals: 

	1. New dedicated API 
	2. Postpone until we add a SingIn API (would we ever?) 
	3. Merge this into IWA (although WAM might not actually perform IWA flow, as it might get a token silently), i.e. when using the broker, if the user call `AcquireTokenByIntegratedWindowsAuth`, call WAM's `AcquireTokenSilent(<current_user>)` 

