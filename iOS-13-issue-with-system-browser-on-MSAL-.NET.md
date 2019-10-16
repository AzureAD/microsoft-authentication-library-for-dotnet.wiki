### If you are using the system browser with iOS 13, please update to [MSAL.NET 4.5.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.5.0), which uses the required presentation context when authenticating on system browser with iOS 13.

**If you are not using 4.5.0+, you will run into the issue listed below:**

Starting with iOS 13, when authenticating using the system browser, MSAL .NET is required to provide a [presentation context]( https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession/3237232-presentationcontextprovider?language=objc) when using `ASWebAuthenticationSession`. Apple added multi-window support, and therefore they need to specifically know where to present the context (this is a breaking change). 

In iOS 12, the AuthenticationSession API was iOS only and apps drew into a single window. However, now, with iPadiOS and macOS support, MSAL .NET will need to give the session a presentationContextProvider, and that presentationContextProvider will provide a window via the PresentationAnchor method.

## Customer impact
Your app is impacted if all of the below are true:
- You have a Xamarin iOS App, and
- You are targeting iOS 13+, and
- You use system browser (default in MSAL .NET) for interactive authentication
- You are using a version lower then 4.5.0 of MSAL .NET
 
## Workaround
- **Update to MSAL.NET 4.5.0**, which includes the necessary fixes for handling the presentation context on iOS 13.

Or,

- Use the [embedded webview]( https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-net-xamarin-android-considerations#use-the-embedded-web-view-optional). Please see the [documentation on enabling the embedded webview on Xamarin iOS]( https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-net-web-browsers#enable-embedded-webviews-on-ios-and-android)
 
Example:
```CSharp
AuthenticationResult authResult;
authResult = app.AcquireTokenInteractively(scopes)
                .WithUseEmbeddedWebView(true)
                .ExecuteAsync();
```
## Notable Concerns Regarding the Workaround to Use the Embedded Webview
- [Caution when targeting B2C using embedded webview and Google auth](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/AAD-B2C-specifics#google-auth-and-embedded-webview)
- **Loss of SSO**           The great benefit of the system browser, and the reason why it is used by default in MSAL .NET, is the sharing of the SSO state with other applications and with web applications without needing a broker. More [information provided here on SSO and the system browser]( https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-net-web-browsers#system-web-browser-on-xamarinios-xamarinandroid)
