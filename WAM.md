MSAL is able to call Web Account Manager, a Windows 10 component that ships with the OS. This component acts as an authentication broker and users of your app benefit from integration with accounts known from Windows, such as the account you signed-in with in your Windows session.

# Availability

MSAL 4.25+ supports WAM on UWP, .NET Classic, .NET Core 3.1, and .NET 5.

For .NET Classic and .NET Core 3.1, WAM functionality is fully supported but you have to add a reference to Microsoft.Identity.Client.Desktop package, alongside MSAL, and instead of `.WithBroker()`, call `.WithWindowsBroker()`.

For .NET 5, target net5.0-windows10.0.17763.0 (or higher) and not just net5.0. Your app will still run on older versions of Windows if you add `<SupportedOSPlatformVersion>7</SupportedOSPlatformVersion>` in the csproj. MSAL will use a browser when WAM is not available.

*To learn more about MSAL WAM, please refer to*: https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-desktop-acquire-token-wam

## New WAM Preview in MSAL 4.44+
The New MSAL WAM Preview is an abstraction layer based on MSAL C++, it enables the most secure authentication patterns provided by Identity including PoP tokens.

MSAL 4.44+ supports WAM on .NET Classic, .NET Core 3.1, and .NET 5. UWP support will be add later.

For .NET Classic and .NET Core 3.1, WAM functionality is fully supported but you have to add a reference to Microsoft.Identity.Client.Broker package, alongside MSAL, and instead of `.WithBroker()`, call `.WithBrokerPreview()`.

## Proof of Possession Access Tokens

MSAL already supports [PoP tokens in confidential client flows](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Proof-Of-Possession-%28PoP%29-tokens) starting MSAL 4.8+, With the new MSAL WAM Broker you can acquire PoP tokens for public client flows as well. 

Bearer tokens are the norm in modern identity flows, however they are vulnerable to being stolen and used to access a protected resource. 

Proof of Possession (PoP) tokens mitigate this threat via 2 mechanisms: 

- they are bound to the user / machine that wants to access a protected resource, via a public / private key pair
- they are bound to the protected resource itself, i.e. a token that is used to access `GET https://contoso.com/transactions` cannot be used to access `GET https://contoso.com/tranfer/100`

For more details, see [RFC 7800](https://tools.ietf.org/html/rfc7800)

## WAM value proposition

Using an authentication broker such as WAM has numerous benefits.

- Enhanced security (your app does not have to manage the powerful refresh token)
- Better support for Windows Hello, Conditional Access and FIDO keys
- Integration with Windows' "Email and Accounts" view
- Better Single Sign-On (users don't have to reenter passwords)
- Most bug fixes and enhancements will be shipped with Windows

## WAM limitations

- B2C and ADFS authorities are not supported. MSAL will fallback to a browser.
- Available on Win10+ and Win Server 2019+. On Mac, Linux and earlier Windows MSAL will fallback to a browser.
- Not available on Xbox.

## WAM calling pattern

You can use the following pattern to use WAM.

```csharp
// 1. Configuration - read below about redirect URI
var pca = PublicClientApplicationBuilder.Create("client_id")
              .WithBrokerPreview()
              .Build();

// Add a token cache, see https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-net-token-cache-serialization?tabs=desktop

// 2. GetAccounts
var accounts = await pca.GetAccountsAsync();
var accountToLogin = // choose an account, or null, or use PublicClientApplication.OperatingSystemAccount for the default OS account

try
{
    // 3. AcquireTokenSilent 
    var authResult = await pca.AcquireTokenSilent(new[] { "User.Read" }, accountToLogin)
                              .ExecuteAsync();
}
catch (MsalUiRequiredException) // no change in the pattern
{
    // 4. Specific: Switch to the UI thread for next call . Not required for console apps.
    await SwitchToUiThreadAsync(); // not actual code, this is different on each platform / tech

    // 5. AcquireTokenInteractive
    var authResult = await pca.AcquireTokenInteractive(new[] { "User.Read" })
                              .WithAccount(accountToLogin)  // this already exists in MSAL, but it is more important for WAM
                              .WithParentActivityOrWindow(myWindowHandle) // to be able to parent WAM's windows to your app (optional, but highly recommended; not needed on UWP)
                              .ExecuteAsync();
}
```

## Redirect URI

WAM redirect URIs do not need to be configured in MSAL, but they must be configured in the app registration.

### Win32 (.NET framework / .NET 5)

```
ms-appx-web://microsoft.aad.brokerplugin/{client_id}
```

## GetAccounts

`GetAccounts` returns accounts of users who have previously logged in interactively into the app.

WAM can also list the OS-wide Work and School accounts which will be made available in the new broker soon. 


## RemoveAsync

- Removes all account information from MSAL's token cache (this includes MSA - i.e. personal accounts - account info and other account information copied by MSAL into its cache).
- Removes app-only (not OS-wide) accounts.

>[!NOTE]
> Apps cannot remove OS accounts. Only users can do that. 