You've been using ADAL.NET and Android broker, and it's finally time to migrate to use the next generation [Microsoft authentication library](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-overview), MSAL.NET, which, as of release 4.9, supports the broker on Android. 

Where to start? This document will help you migrate your Xamarin Android app from ADAL to MSAL.

## Prerequisites
This document assumes that you already have a Xamarin Android app that is integrated with the Android broker. If you do not, it would be best to move directly to MSAL.NET and begin the broker implementation there. See [this documentation](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS#brokered-authentication-for-android) for details on invoking the Android broker in MSAL.NET with a new application.

## Background
### What are brokers?
Brokers are applications, provided by Microsoft, on Android and iOS ([Microsoft Authenticator](https://www.microsoft.com/en-us/account/authenticator) on iOS and Android, InTune Company Portal on Android). 

They enable:

- Single-Sign-On,
- Device identification, which is required by some [conditional access policies](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/overview) (See [Device management](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/conditions#device-platforms))
- Mobile device management which is often required for enterprise scenarios (See [Mobile Device Management](https://docs.microsoft.com/en-us/intune/fundamentals/what-is-device-management))
- Application identification verification, also required in some enterprise scenarios (See for instance [Intune mobile application management, or MAM](https://docs.microsoft.com/en-us/intune/mam-faq))

## Migrate from ADAL to MSAL
### **Step One: Enable the Broker**
<table>
<tr><td>Current ADAL code:</td><td>MSAL counterpart:</td></tr>
<tr><td>
In ADAL.NET, broker support was enabled on a per-authentication context basis, it is disabled by default. You had to set a 

`useBroker`
flag to true in the 

`PlatformParameters`
 constructor in order to call broker:

```CSharp
public PlatformParameters(
        UIViewController callerViewController, 
        bool useBroker)
```
Also, in the platform specific code, in this example, in the page renderer for Android, set the 
`useBroker` 
flag to true:
```CSharp
page.BrokerParameters = new PlatformParameters(
          this, 
          true, 
          PromptBehavior.SelectAccount);
```

Then, include the parameters in the acquire token call:
```CSharp
 AuthenticationResult result =
                    await
                        AuthContext.AcquireTokenAsync(
                              Resource, 
                              ClientId, 
                              new Uri(RedirectURI), 
                              platformParameters)
                              .ConfigureAwait(false);
```

</td><td>
In MSAL.NET, broker support is enabled on a per-Public Client Application basis. It is disabled by default. You must use the 

`WithBroker()` 
parameter (set to true by default) in order to call broker:

```CSharp
var app = PublicClientApplicationBuilder
                .Create(ClientId)
                .WithBroker()
                .WithReplyUri(redirectUriOnAndroid)
                .Build();
```
In the Acquire Token call:
```CSharp
result = await app.AcquireTokenInteractive(scopes)
             .WithParentActivityOrWindow(App.RootViewController)
             .ExecuteAsync();
```
</table>

### **Step Two: Set a UIViewController()**
In ADAL.NET, you passed in the UIViewController as part of the PlatformParameters (see example in Step One). However, in MSAL.NET, to give the developer more flexibility, an object window is used, but not required in regular Android usage. However, in order to use the broker, you will need to set the object window in order to send and receive responses from broker. 
<table>
<tr><td>Current ADAL code:</td><td>MSAL counterpart:</td></tr>
<tr><td>
The UIViewController is passed into the PlatformParamters in the Android specific platform.

```CSharp
page.BrokerParameters = new PlatformParameters(
          this, 
          true, 
          PromptBehavior.SelectAccount);
```
</td><td>
In MSAL.NET, you will need to do two things to set the object window for Android:

1) In 
`AppDelegate.cs`
, set the 
`App.RootViewController`
 to a new 
`UIViewController()`. 
This will make sure there is a UIViewController with the call to the broker. If it is not set correctly, you may get this error:
`"uiviewcontroller_required_for_android_broker":"UIViewController is null, so MSAL.NET cannot invoke the Android broker. See https://aka.ms/Brokered-Authentication-for-Android"`
2) On the AcquireTokenInteractive call, use the 
`.WithParentActivityOrWindow(App.RootViewController)`
 and pass in the reference to the object window you will use.

**For example:**

In `App.cs`:
```CSharp
   public static object RootViewController { get; set; }
```
In `AppDelegate.cs`:
```CSharp
   LoadApplication(new App());
   App.RootViewController = new UIViewController();
```
In the Acquire Token call:
```CSharp
result = await app.AcquireTokenInteractive(scopes)
             .WithParentActivityOrWindow(App.RootViewController)
             .ExecuteAsync();
```

</table>

### **Step Three: Update AppDelegate to handle the callback**
Both ADAL and MSAL will call the broker, and broker will, in turn, call back to your application through the `OpenUrl` method of the `AppDelegate` class. More information available [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS#step-two-update-appdelegate-to-handle-the-callback)

:heavy_check_mark:**There are no changes here between ADAL.NET and MSAL.NET**

### **Step Four: Register your RedirectUri in the application portal**
ADAL.NET and MSAL.NET use URLs to invoke the broker and return the broker response back to the app. Fortunatly, the URL schemes are the same for ADAL and MSAL so you will not need to make any changes here. More information available [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS#step-four-register-your-redirecturi-in-the-application-portal)

:heavy_check_mark:**There are no changes here between ADAL.NET and MSAL.NET**