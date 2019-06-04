**[Feature coming in future release of MSAL v4.x]**
## Why use brokers on Xamarin.iOS and Xamarin.Android applications? 
On Android and iOS, brokers enable:

- Single Sign On (SSO). Your users won't need to sign-in to each application.
- Device identification. By accessing the device certificate which was created on the device when it was workplace joined.
- Application identification verification. When an application calls the broker, it passes its redirect url, and the broker verifies it.

To enable one of these features, application developers need to set the `WithBroker()` parameter to true when calling the `PublicClientApplicationBuilder.CreateApplication` method, and follow the steps below for [iOS](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS#brokered-authentication-for-ios) or [Android]() applications.

## Brokered Authentication for iOS

Follow the steps below to enable your Xamarin.iOS app to talk with the [Microsoft Authenticator](https://itunes.apple.com/us/app/microsoft-authenticator/id983156458) app.

### Step One: Enable broker support
Broker support is enabled on a per-PublicClientApplication basis. It is disabled by default. You must set the `WithBroker()` parameter to true when creating the PublicClientApplication through the PublicClientApplicationBuilder.

```CSharp
var app = PublicClientApplicationBuilder
                .Create(ClientId)
                .WithBroker(true)
                .WithReplyUri(redirectUriOnIos) // $"msauth.{Bundle.Id}://auth" (see step 5 below)
                .Build();
```

### Step Two: Update AppDelegate to handle the callback
When MSAL.NET calls the broker, the broker will, in turn, call back to your application through the `OpenUrl` method of the `AppDelegate` class. Since MSAL will wait for the token from the broker, your application needs to cooperate to call MSAL.NET back. You do this by updating the `AppDelegate.cs` file to override the method below.

```CSharp
public override bool OpenUrl(UIApplication app, NSUrl url, 
                             string sourceApplication,
                             NSObject annotation)
{
    if(AuthenticationContinuationHelper.IsBrokerResponse(sourceApplication))
    {
       AuthenticationContinuationHelper.SetBrokerContinuationEventArgs(url);
       return true;
    }
    
    else if (!AuthenticationContinuationHelper.SetAuthenticationContinuationEventArgs(url))
    {	            
       return false;	              
    }
	
    return true;	 
}	        
```

This method is invoked every time the application is launched and is used as an opportunity to process the response from the broker and complete the authentication process initiated by MSAL.NET.

### Step Three: Register a URL Scheme
MSAL.NET uses URLs to invoke the broker and then return the broker response back to your app. To finish the round trip, you need to register a URL scheme for your app in the `Info.plist` file.

The `CFBundleURLSchemes` name must include `msauth.` as a prefix, followed by your `CFBundleURLName`.

`$"msauth.(BundleId)"`

For example:`msauth.com.yourcompany.xforms`

Note that this will become part of the RedirectUri used for uniquely identifying your app when receiving the response from the broker.

```CSharp
 <key>CFBundleURLTypes</key>
    <array>
      <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>com.yourcompany.xforms</string>
        <key>CFBundleURLSchemes</key>
        <array>
          <string>msauth.com.yourcompany.xforms</string>
        </array>
      </dict>
    </array>
```

### Step Four: LSApplicationQueriesSchemes
MSAL uses `–canOpenURL:` to check if the broker is installed on the device. In iOS 9, Apple locked down what schemes an application can query for. You will need to add **`msauthv2`** to the `LSApplicationQueriesSchemes` section of your `Info.plist` file.

```CSharp 
<key>LSApplicationQueriesSchemes</key>
    <array>
      <string>msauthv2</string>
    </array>
```

### Step Five: Register your RedirectUri in the application portal
Using the broker adds an extra requirement on your redirectUri. The redirectUri must have the following format:
```CSharp
$"msauth.{Bundle.Id}://auth"
```
For example:
```CSharp
public static string redirectUriOnIos = "msauth.com.yourcompany.XForms://auth"; 
```
You'll notice the RedirectUri matches the `CFBundleURLSchemes` name you included in the `Info.plist` file.

This Redirect URI needs to be registered on the app registration portal (https://portal.azure.com) as a valid redirect URI for your application. 