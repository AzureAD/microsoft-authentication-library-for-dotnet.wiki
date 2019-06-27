# MSAL.NET 4.1 to be released

We are excited to release an incremental update of MSAL.NET addressing some of the issues you raised, and bringing:

- Improved options to control the way the System Web browser will handle the communication with the user in case of success or failure
- A new property named `Classification` on `MsalUiRequiredException` to help you providing an optimal user experience when you receive an invalid grant error.
- Bug fixes
- (maybe more features? improved CA? Client assertions? DefaultRedirectURI?

## Improved experience with the system web browser (on .NET Core)

From MSAL.NET 4.0.0, you have been able to use the interactive token acquisition with .NET Core, by delegating the sign-in and consent part to the system Web browser on your machine. MSAL.NET 4.1, brings improvements to this experience by helping you run a specific browser if you wish, and by giving you ways to decide what to display to the user in case of a successful authentication, and in case of failure

MSAL.NET 4.1 adds a new class named `SystemWebViewOptions` which enables you to specify:
- the URI to navigate to (`BrowserRedirectError`), or the HTML fragment to display (`HtmlMessageError`) in case of sign-in / consent errors in the System web browser
- the URI to navivate to (`BrowserRedirectSuccess`), or the HTML fragment to display (`HtmlMessageSuccess`) in case of successful sign-in / consent.
- the action to run to start the system browser. For this you cnan provide your own implementation by setting the `OpenBrowserAsync` delegate. The class also provides a default implementation for two browsers: `OpenWithEdgeBrowserAsync` and `OpenWithChromeEdgeBrowserAsync`, respectively for Microsoft Edge and [Edge on Chromium](https://www.windowscentral.com/faq-edge-chromium).

```CSharp
public class SystemWebViewOptions
{
 public SystemWebViewOptions();
 public Uri BrowserRedirectError { get; set; }
 public Uri BrowserRedirectSuccess { get; set; }
 public string HtmlMessageError { get; set; }
 public string HtmlMessageSuccess { get; set; }
 public Func<Uri, Task> OpenBrowserAsync { get; set; }
 public static Task OpenWithChromeEdgeBrowserAsync(Uri uri);
 public static Task OpenWithEdgeBrowserAsync(Uri uri);
}
```

To use this structure you can write something like the following:

```CSharp
IPublicClientApplication app;
...

options = new SystemWebViewOptions
{
 HtmlMessageError = "<b>Sign-in failed. You can close this tab ...</b>",
 BrowserRedirectSuccess = "https://contoso.com/help-for-my-awesome-commandline-tool.html"
};

var result = app.AcquireTokenInteractive(scopes)
                .WithEmbeddedWebView(false)       // The default in .NET Core
                .WithSystemWebViewOptions(options)
                .Build();
```

## New `Classification` property on `MsalUiRequiredException`

One of common status codes returned from authentication libraries in silent mode today is InvalidGrant. This status code means that the application should call the authentication library again, but in interactive mode. Additional user interaction is required before authentication token can be issued

```CSharp
AuthenticationResult res;
try
{
 res = await application.AcquireTokenSilent(scopes, account)
                        .ExecuteAsync();
}
catch (MsalUiRequiredException ex) when (ex.ErrorCode == MsalError.InvalidGrantError)
{
    switch (ex.Classification)
    {
        case MsalUiRequiredException.MessageOnly:
            // You might want to call AcquireTokenInteractive() to show a message that explains the condition. 
            // AcquireTokenInteractively() will return UserCanceled error after the user reads the message 
            // and closes the window. 
            // Calling application may choose to hide flows that result in message_only if the user is unlikely to benefit from the message
            try
            {
                res = await application.AcquireTokenInteractive(scopes)
                                                    .ExecuteAsync();
            }
            catch (MsalClientException ex2) when (ex2.ErrorCode == MsalError.AuthenticationCanceledError)
            {
                // Do nothing. The user has seen the message
            }
            break;

        case MsalUiRequiredException.AdditionalAction:
        // You might want to call AcquireTokenInteractive() to show a message that explains the remedial action. 
        // The calling application may choose to hide flows that require additional_action if the user 
        // is unlikely to complete the remedial action (even if this means a degraded experience)

        case MsalUiRequiredException.BasicAction:
        // Call AcquireTokenInteractive()

        case MsalUiRequiredException.ConsentRequired:
        // Call AcquireTokenInteractive() for user to give consent.

        case MsalUiRequiredException.UserPasswordExpired:
        // 	Call AcquireTokenInteractive() so that user can reset their password

        case "":
            // Condition may be resolved by user interaction during the interactive authentication flow.

            res = await application.AcquireTokenInteractive(scopes)
                                                .ExecuteAsync();
            break;

        default:
            break;
    }

```
## Bug fixes