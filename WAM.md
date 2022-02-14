MSAL is now able to call Web Account Manager, a Windows 10 component that ships with the OS. This component acts as an authentication broker. 

## Availability

MSAL 4.25+ supports WAM on UWP, .NET Classic, .NET Core 3.x, and .NET 5.

For .NET Classic and .NET Core 3.x, WAM functionality is fully supported but you have to add a reference to [Microsoft.Identity.Client.Desktop](https://www.nuget.org/packages/Microsoft.Identity.Client.Desktop/) package, alongside MSAL, and instead of `WithBroker()`, call `.WithWindowsBroker()`.

For .NET 5, please make sure to target `net5.0-windows10.0.17763.0` (or higher) and not just `net5.0`. Your app will still run on older versions of Windows if you add `<SupportedOSPlatformVersion>7</SupportedOSPlatformVersion>` in the csproj. MSAL will use a browser when WAM is not available.


## WAM value proposition

* Enhanced security (your app does not have to manage the powerful refresh token)
* Better support for Windows Hello, Conditional Access and FIDO keys
* Integration with Windows' "Email and Accounts" view
* Better Single Sing-On (users don't have to re-enter passwords)
* Most bug fixes and enhancements will be shipped with Windows 


## WAM limitations 

* B2C and ADFS authorities are not supported. MSAL will fallback to a browser.
* Available on Win10+ and Win Server 2019+. On Mac, Linux and earlier Windows MSAL will fallback to a browser.
* Not available on Xbox 

## WAM calling pattern 

```csharp

// 1. Configuration - read below about redirect URI
var pca = PublicClientApplicationBuilder.Create("client_id")
              .WithBroker()
              .Build();

// 2. Token cache persistence (not required on UWP as MSAL does it for you)
CacheHelper.BindCache(pca.UserTokenCache); 

// 3. GetAccounts
var accounts = await pca.GetAccountsAsync();
var accountToLogin = // choose an account, or null, or use PublicClientApplication.OperatingSystemAccount for the default OS account

try
{
    // 4. AcquireTokenSilent 
    var authResult = await pca.AcquireTokenSilent(new[] { "User.Read" }, accountToLogin)
                              .ExecuteAsync();
}
catch (MsalUiRequiredException) // no change in the pattern
{
    // 5. New! Switch to the UI thread for next call . Not required for console apps.
    await SwitchToUiThreadAsync(); // not actual code, this is different on each platform / tech

    // 6. AcquireTokenInteractive
    var authResult = await pca.AcquireTokenInteractive(new[] { "User.Read" })
                              .WithAccount(accountToLogin)  // this already exists in MSAL, but it is more important for WAM
                              .WithParentActivityOrWindow(myWindowHandle) // to be able to parent WAM's windows to your app (optional, but highly recommended; not needed on UWP)
                              .ExecuteAsync();
}

```

## 1. Configuration

Call `.WithBroker(true)`. If a broker is not present (e.g. Win8.1, Mac, or Linux), then MSAL will fallback to a browser! Redirect URI rules apply to the browser.

### Redirect URI

The redirect URIs required for WAM are shown below. Developers do **not need** to configure these in MSAL, however they must add them to app registration in Azure Portal.

### Win32 (.NET framework / .NET 5) 

```ms-appx-web://microsoft.aad.brokerplugin/{client_id}```

### UWP

```csharp
            // returns smth like S-1-15-2-2601115387-131721061-1180486061-1362788748-631273777-3164314714-2766189824
            string sid = WebAuthenticationBroker.GetCurrentApplicationCallbackUri().Host.ToUpper();

            // the redirect uri you need to register
            string redirectUri = $"ms-appx-web://microsoft.aad.brokerplugin/{sid}";
```

## 2. Token cache persistence

It's important to persist MSAL's token cache because MSAL needs to save internal WAM account IDs there. Without it, restarting the app means that `GetAccounts` API will miss some of the accounts. Note that on UWP, MSAL knows where to save the token cache.

## 3. GetAccounts

`GetAccounts` returns accounts of users who have previously logged in interactively into the app. 

In addition to this, WAM can list the OS-wide Work and School accounts configured in Windows (for Win32 apps but not for UWP apps). To opt-into this feature, set `ListWindowsWorkAndSchoolAccounts` in `WindowsBrokerOptions` to **true**. [Advanced Options](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/WAM#advanced-options) describes how to enable it. 

Applications cannot remove accounts from Windows! See [RemoveAsync](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/WAM#7-removeasync) for details.

Note: Microsoft (i.e. outlook.com etc.) accounts will not be listed in Win32 nor UWP for privacy reasons.

## 4. AcquireTokenSilent

There are no changes to how this API should be used.

## 5. Move back to the UI thread

WAM's interactive operations require being on the UI thread. MSAL throws a meaningful exception when not on UI thread. This does NOT apply to console apps.

## 6. AcquireTokenInteractive 

### 6.1 WithAccount

Provides an "accelerated" authentication experience if:

1. the MSAL account was originally obtained via WAM (i.e. via `AcquireTokenInteractive` with picker) OR
1. WAM can find a Work and School account in Windows

### 6.2 Interactive + login hint

WAM is not able to pre-populate the username field with a login hint, unless an Work and School account with the same username is found in Windows.

![interactive](https://user-images.githubusercontent.com/12273384/94662498-612aa480-0300-11eb-9e3c-80909e4ddc07.png)

### 6.3 Interactive with Account Picker

In all other cases MSAL will display the account picker:

![account_picker](https://user-images.githubusercontent.com/12273384/94662380-37717d80-0300-11eb-9b26-299ce826eeca.png)

Note that the user can add a new account to the list, not present in Windows. 

### 6.4 New accounts will be remembered by Windows

If the user chooses the new account route, please note that Windows will remember this account in the "Email & Accounts" section. Work and School have the option of joining the organization's directory or opting out completely, in which case the account will not appear under "Email & Accounts". Microsoft accounts are automatically added to Windows. Apps cannot list these accounts programmatically (but only through the Account Picker).

## 7. RemoveAsync
- Removes all account information from MSAL's token cache (this includes MSA - i.e. personal accounts - account info and other account information copied by MSAL into its cache).
- Removes app-only (not OS-wide) accounts.

Note: Apps cannot remove OS accounts. Only users can do that. If an OS account is passed into `RemoveAsync`, and then `GetAccounts` is called with `ListWindowsWorkAndSchoolAccounts` enabled - the same OS account will still be returned. See [GetAccounts](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/WAM#3-getaccounts) for details.

## Advanced options

```csharp
.WithWindowsBrokerOptions(new WindowsBrokerOptions()
{
    // GetAccounts will return Work and School accounts from Windows
    // Note that NEW Microsoft apps (1st parties) can also list MSA accounts
    ListWindowsWorkAndSchoolAccounts = true,

    // Legacy support for 1st party apps only
    MsaPassthrough = true
})
```

## Troubleshooting



### Using WAM in an elevated process

Internally MSAL.NET uses native Windows methods ([COM](https://docs.microsoft.com/en-us/windows/win32/com/the-component-object-model)) to integrate with WAM. When an app that uses MSAL is run as an elevated process, some of these calls within WAM may fail due to different process security levels. Starting with version [4.32.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.32.0), MSAL will display a descriptive error message when it detects that the app process is elevated and WAM returned no accounts.

One solution is to not run the app as elevated, if possible. Another potential workaround is to call `WindowsNativeUtils.InitializeProcessSecurity` method when the app starts up. This will set the security of the processes used by WAM to the same levels. See [this sample app](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/blob/master/tests/devapps/WAM/NetCoreWinFormsWam/Program.cs#L18-L21) for an example. However, note, that this workaround is not guaranteed to succeed to due external factors like the underlying CLR behavior. In that case, an `MsalClientException` will be thrown. See issue [#2560](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/2560) for additional information.

### Accounts Settings Pane opens and closes very quickly

`Add-AppxPackage -register "C:\Windows\SystemApps\Microsoft.AccountsControl_cw5n1h2txyewy\AppxManifest.xml" -DisableDevelopmentMode`

### MsalServiceException with error code WAM-plugin_process_interrupted. 
This error occurs due to 2 basic scenarios:
1. When application is making user-initiated action, for example saving file in cloud. In this case, this is the application responsibility to display error to the user in non-intrusive way and have a control element, which allow user to repeat the action again.
2. When application doing some background operations, like syncing emails. For such operation it is important to do back off retry logic.

## Sample

[WPF sample that uses WAM](https://github.com/azure-samples/active-directory-dotnet-desktop-msgraph-v2)

[UWP sample that uses WAM, along Xamarin](https://github.com/Azure-Samples/active-directory-xamarin-native-v2/tree/master/2-With-broker)
