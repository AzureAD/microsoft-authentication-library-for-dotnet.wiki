## Web browsers in MSAL.NET

One important understanding with authentication libraries and Azure AD is the fact that when getting a token interactively, the content of the dialog box is not provided by the library, but really by the STS. The authentication endpoint sends some HTML and JavaScript which control the interaction. Delegating this dialog (this dance) to the STS has many advantages:

- Enabling redirections to other identity providers (for instance login-in with a work school account or a personal account with MSAL, or with a social account with B2C)
- Letting the STS control conditional access, for instance by having the user do multiple factor authentication during this authentication phase (entering a windows hello pin, or being called on their phone, or on an authentication app on their phone). In cases where multi factor authentication is required and the user has not set it up yet, they can even set it up just in time in the same dialog, entering their mobile phone number, and being guided to install an authentication application and scan a QR tag to add their account. This is an amazing experience!
- Letting the user change their password in this same dialog when the password has expired (providing additional fields for the old password and the new password)
- Enabling branding of the tenant, or the application (images) controlled by the Azure AD tenant admin / application owner.
- Enabling the user to consent to let the application access resources / scopes in his name just after the authentication.
- Last, but not least, the password (if one was typed) is never stored by the application, nor the library.

## By default, MSAL.NET supports a system web browser on Xamarin.iOS and Xamarin.Android

To host this interaction with the STS, ADAL.NET only uses an **embedded** web browser. For all the platforms that provide UI (read not .NET Core), a dialog is provided by the library embedding a Web browser control. MSAL.NET also uses an embedded web view for the .NET Desktop, and WAB for the UWP platforms and windows phone 8.1 applications, but it leverages by default the **system web browser** for Xamarin iOS and Xamarin Android applications.

Using the system browser has the big advantage of sharing the SSO state with other applications and with web applications without needing a broker (company portal / Authenticator). The system browser was used, by default, in the MSAL.NET for the Xamarin iOS and Xamarin Android platforms because on those, the system web browser occupies the whole screen, and the user experience is positive. The system web view is not distinguishable from a dialog. On iOS, though, the user might have to give consent for the browser to call back the application, which can be anoying

For desktop applications, however, launching a System web view leads to a very weird user experience, as the user sees the browser, where they might already have other tabs opened, and there the user gets a page asking them to close this window. If the user does not pay attention, they can close the whole browser (including other tabs which are unrelated to the authentication). Leveraging the system browser on desktop  would also require opening local ports and listening on them, which might require advanced permissions for the application, and you, users, or administrators migth be reluctant about that.

## You can also enable Embedded Webviews in Xamarin.iOS and Xamarin.Android apps

To host the user interaction with the STS, MSAL.NET also supports an **embedded** webview option since MSAL.NET 2.0.0-preview. (For ADAL.NET, embedded webview is the only option supported).
As a developer using MSAL.NET targeting Xamarin, you may choose to use either embedded webviews or system browsers, depending on the user experience and security concerns you want to target.

Note that as of today, MSAL.NET does not yet support the Android and iOS brokers, and therefore if you need to provide Sigle Sign On (SSO), the system browser might still be a better option. This is on the backlog to support brokers with embedded web browser.

### Visual Differences Between Embedded Webview and System Browser in MSAL.NET

**Interactive sign-in with MSAL.NET using embedded webview:**

![embedded](https://user-images.githubusercontent.com/19942418/40319714-f5df7a36-5cdd-11e8-9efc-9f1b6661f4be.PNG)

**Interactive sign-in with MSAL.NET using system browser:**

![systemBrowser](https://user-images.githubusercontent.com/19942418/40319616-a563346c-5cdd-11e8-82d3-2328bef9c172.PNG)

### Developer Options

As a developer using MSAL.NET, you have several options for displaying the interactive dialog from STS:

- **System browser.** The system browser is set by default in the library. Please note that when using system browser in Android, the device must have Chrome or Chrome custom tabs installed. If not, authentication will fail. Please see the section on [Debugging issues with Chrome](t#debugging-issues-with-chrome) below for more information.
- **Embedded webview.** To use only embedded webview in MSAL.NET, there are overloads of the `UIParent()` constructor available for Android and iOS.

    > iOS:

    ```CSharp
    public UIParent(bool useEmbeddedWebview)
    ```

    > Android:

    ```CSharp
    public UIParent(Activity activity, bool useEmbeddedWebview)
    ```

#### Choosing between embedded web browser or system browser on Xamarin.iOS

In your iOS app, in `AppDelegate.cs` you can use either system browser or embedded webview.

```CSharp
// Use only embedded webview
App.UIParent = new UIParent(true);

// Use only system browser
LoadApplication(new App());
```

#### Choosing between embedded web browser or system browser on Xamarin.Android

In your Android app, in `MainActivity.cs` you can decide how to implement the webview options.

```CSharp
// Use only embedded webview
App.UIParent = new UIParent(Xamarin.Forms.Forms.Context as Activity, true);

// or
// Use only system browser
App.UIParent = new UIParent(Xamarin.Forms.Forms.Context as Activity);
```

#### Detecting the presence of Chrome / Chrome tabs on Xamarin.Android

If you want to use the system web browser to enable SSO with the apps running in the browser, but are worried about the user experience for Android devices not having Chrome, you have the option to decide by calling the `IsSystemWebViewAvailable()` method in `UIParent`. This method returns *true* if the PackageManager detects Chrome or Chrome custom tabs and *false* if they are not detected on the device.

Based on the value returned by this method, and your requirements, as the developer, you can make a decision:

- You can return a custom error message to the user. For example: "Please install Chrome to continue with authentication" -OR-
- You can fallback to the embedded webview option and launch the UI as an embedded webview

The code below shows how you would do the later:

```CSharp
bool useEmbeddedWebview = UIParent.IsSystemWebviewAvailable();
if (useEmbeddedWebview)
{
    // Chrome present on device, use system browser
    App.UIParent = new UIParent(Xamarin.Forms.Forms.Context as Activity);
}
else
{
    // Chrome not present on device, use embedded webview
    App.UIParent = new UIParent(Xamarin.Forms.Forms.Context as Activity, true);
}
```

### Debugging issues with Chrome when using the system web view option

System browser in MSAL.NET can only launch with Chrome or Chrome custom tabs available on the device. If the device does not have this installed, authentication will fail. You might get one of the following errors:

```No Activity found to handle Intent { act=android.intent.action.VIEW cat=[android.intent.category.BROWSABLE] dat=https://login.microsoftonline.com/... pkg=com.android.chrome launchParam=MultiScreenLaunchParams { mDisplayId=0 mFlags=0 }```

Based on the error message, `pkg=com.android.chrome`, Chrome is not installed on the device.

You might also get an `ActivityNotFoundException` related to Chrome not being installed on the device

## .NET Core does not support interactive authentication

Note, finally, that for .NET Core, acquisition of tokens interactively is not available. Indeed, .NET Core does not provide UI yet.