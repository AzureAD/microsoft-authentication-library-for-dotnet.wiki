## Xamarin iOS specific considerations
On iOS, you need to override the OpenUrl method of the FormsApplicationDelegate derived class and call the SetAuthenticationAgentContinuationEventArgs method of the `AuthenticationAgentContinuationHelper` MSAL class.

```CSharp
public override bool OpenUrl(UIApplication app, NSUrl url, NSDictionary options)
{
    if (!AuthenticationContinuationHelper.SetAuthenticationContinuationEventArgs(url))
    {
         return false;
    }

    return true;
}
```
you will also need to defined a URL scheme, require permissions for your app to call another app, have a specific form for the redirect URL, and register this redirect URL in the [Azure portal](https://portal.azure.com)

### Enable KeyChain Groups
On iOS, in order to make the token cache work and have the `AcquireTokenSilentAsync` work, multiple steps must be followed :
1. Enable Keychain access in your `Entitlements.plist` file and specify in the **Keychain Groups** your bundle identifier.
2. In your project options, on iOS **Bundle Signing view**, select your `Entitlements.plist` file for the Custom Entitlements field.
3. When signing a certificate, make sure XCode uses the same Apple Id.

### Enable token cache sharing across iOS applications

From MSAL 2.x, you can specify the Keychain Security Group to use for persisting the token cache. This enables you to share the token cache between several applications having the same keychain security group ([ADAL.NET](https://aka.ms/adal-net) and MSAL.NET Xamarin.iOS applications as well as native iOS applications developed with [ADAL.objc](https://github.com/AzureAD/azure-activedirectory-library-for-objc) or [MSAL.objc](https://github.com/AzureAD/microsoft-authentication-library-for-objc)). For this, you need to set the `KeychainSecurityGroup` property of `PublicClientApplication` to the same value in all the applications.

#### Use `iOSKeychainSecurityGroup` Property


Previously, from MSAL 2.x, developers were forced to include the TeamId prefix, which will change between dogfood and development time. Now, from MSAL 2.7.x, MSAL will resolve the TeamId prefix during runtime. When using this property, the value should not contain the TeamId prefix. Use the new `iOSKeychainSecurityGroup` property, which does not require developers to provide the TeamId, as the previous `KeychainSecurityGroup` property is now obsolete. 


### Enable keychain access
From MSAL 2.x and ADAL 4.x, the TeamId is used to access the keychain, this enables the authentication libraries to provide SSO between applications of the same publisher. 

What is the [TeamIdentifierPrefix](https://docs.microsoft.com/en-us/xamarin/ios/deploy-test/provisioning/entitlements?tabs=vsmac) (TeamId)? It is a unique identifier (company or personal) in the App Store. The AppId is unique for an app. If you have more than one app, the TeamId for all the apps will be the same, but the AppId will be different. The keychain access group is prefixed by TeamId automatically for each group by the system. It's how the OS enforces that apps from the same publisher can access the shared keychain. 

When initializing the PublicClientApplication, if you receive an `MsalClientException` with the message: `TeamId returned null from the iOS keychain...`, you will need to do the following in the iOS Xamarin app:
- In VS, under Debug tab, go to  nameOfMyApp.iOS Properties...
- Then go to iOS Bundle Signing 
- Under Custom Entitlements, click the ... and select the Entitlements.plist file from your app

- In the csproj file of the iOS app, you should have this line now included:
``` <CodesignEntitlements>Entitlements.plist</CodesignEntitlements> ```

- **Rebuild** the project.

This is _in addition_ to enabling keychain access in the `Entitlements.plist` file, using either the below access group or your own:
```Xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>keychain-access-groups</key>
  <array>
    <string>$(AppIdentifierPrefix)com.microsoft.adalcache</string>
  </array>
</dict>
</plist>
```

### Sample illustrating Xamarin iOS specific properties
More details are provided in the [iOS Specific Considerations](https://github.com/azure-samples/active-directory-xamarin-native-v2#ios-specific-considerations) paragraph of the following sample's readme.md file:

Sample | Platform | Description 
------ | -------- | -----------
[https://github.com/Azure-Samples/active-directory-xamarin-native-v2](https://github.com/azure-samples/active-directory-dotnet-native-uwp-v2) | Xamarin iOS, Android, UWP | A simple Xamarin Forms app showcasing how to use MSAL to authenticate MSA and Azure AD via the AAD V2.0 endpoint, and access the Microsoft Graph with the resulting token. ![](https://github.com/Azure-Samples/active-directory-xamarin-native-v2/blob/master/ReadmeFiles/Topology.png)