## Xamarin iOS specific considerations
On iOS, you need to override the OpenUrl method of the FormsApplicationDelegate derived class and call the SetAuthenticationAgentContinuationEventArgs method of the `AuthenticationAgentContinuationHelper` MSAL class.

```CSharp
protected override void OpenUrl(UIApplication app, NSUrl url, NSDictionary options)
{
 AuthenticationContinuationHelper.SetBrokerContinuationEventArgs(url);
 return true;
}

```
you will also need to defined a URL scheme, require permissions for your app to call another app, have a specific form for the redirect URL, and register this redirect URL in the [Azure portal](https://portal.azure.com)

## Enable KeyChain Groups
On iOS, in order to make the token cache work and have the `AcquireTokenSilentAsync` work, multiple steps must be followed :
1. Enable Keychain access in your `Entitlements.plist` file and specify in the **Keychain Groups** your bundle identifier.
2. In your project options, on iOS **Bundle Signing view**, select your `Entitlements.plist` file for the Custom Entitlements field.
3. When signing a certificate, make sure XCode uses the same Apple Id.

## Enable token cache sharing across iOS applications

## Sample illustrating Xamarin iOS specific properties
More details are provided in the [iOS Specific Considerations](https://github.com/azure-samples/active-directory-xamarin-native-v2#ios-specific-considerations) paragraph of the following sample's readme.md file:

Sample | Platform | Description 
------ | -------- | -----------
[https://github.com/Azure-Samples/active-directory-xamarin-native-v2](https://github.com/azure-samples/active-directory-dotnet-native-uwp-v2) | Xamarin iOS, Android, UWP | A simple Xamarin Forms app showcasing how to use MSAL to authenticate MSA and Azure AD via the AAD V2.0 endpoint, and access the Microsoft Graph with the resulting token. ![](https://github.com/Azure-Samples/active-directory-xamarin-native-v2/blob/master/ReadmeFiles/Topology.png)