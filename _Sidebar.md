### Getting started with MSAL.NET
- [Home](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki)
- [Why use MSAL.NET?](MSAL.NET-supports-multiple-application-architectures-and-multiple-platforms)
- [Scenarios](scenarios)
- [Register your app with AAD](Register-your-application-with-Azure-Active-Directory)
- [Client Applications](Client-Applications)
- [Acquiring Tokens](Acquiring-Tokens)
- [MSAL Samples](https://docs.microsoft.com/en-us/azure/active-directory/develop/sample-v2-code)

### Acquiring tokens
- [AcquireTokenSilent](AcquireTokenSilentAsync-using-a-cached-token)

#### Desktop/Mobile apps
- [AcquireTokenInteractive](Acquiring-tokens-interactively)
    - [.NET Core](System-Browser-on-.Net-Core)
    - [Xamarin Android](Xamarin-Android-specifics)
        - [Leveraging the Broker on Android](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS-and-Android#brokered-authentication-for-android)
        - [How to migrate from using Android Broker on ADAL.NET to MSAL.NET](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/How-to-migrate-from-using-Android-Broker-on-ADAL.NET-to-MSAL.NET)
        - [System Browser on Android](Android-system-browser)
    - [Xamarin iOS](Xamarin-iOS-specifics)
        - [Leveraging the Broker on iOS](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Leveraging-the-broker-on-iOS-and-Android#brokered-authentication-for-ios)
        - [How to migrate from using iOS Broker on ADAL.NET to MSAL.NET](How-to-migrate-from-using-iOS-Broker-on-ADAL.NET-to-MSAL.NET)
        - [Brokered auth on iOS 13](Brokered-Auth-on-iOS-13)
    - [UWP](UWP-specifics)
    - [Custom Browser](CustomWebUi)
    - Applying an [AAD B2C policy](AAD-B2C-specifics)
- [Integrated Windows Authentication](Integrated-Windows-Authentication) for domain or AAD joined machines
- [Username / Password](Username-Password-Authentication)
- [Device Code Flow](Device-Code-Flow) for devices without a Web browser
- [ADFS support](ADFS-support)

#### Web Apps / Web APIs / daemon apps
- [Acquiring a token for the app](Client-credential-flows)
- [Acquiring a token on behalf of a user](on-behalf-of) Service to Services calls
- [Acquiring a token by authorization code](Acquiring-tokens-with-authorization-codes-on-web-apps) in Web Apps

### Advanced topics
- [High Availability](High-availability)
- [Token cache serialization](token-cache-serialization)
- [Clearing the cache](clearing-token-cache)
- [Logging](logging)
- [Exceptions in MSAL](exceptions)
  - [UiRequired exception classification](MsalUiRequiredException-classification)
  - [Retry-After](retry-after)
- [Provide your own Httpclient and proxy](httpclient)
- [Differences between ADAL.NET and MSAL.NET Apps](Adal-to-Msal)
- [PowerShell support](PowerShell-support)
- [Testing apps that use MSAL](Testing-an-app-using-MSAL)
- [Experimental Features](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Experimental-Features)
- [Proof of Possession (PoP) tokens](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Proof-Of-Possession-(PoP)-tokens)

### News
- [MSAL.NET 4.6.0](msal-net-4.6)
- [MSAL.NET 4.5.0](msal-net-4.5)
- [MSAL.NET 4.3.0](msal-net-4.3)
- [MSAL.NET 4.0.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/msal-net-4#msalnet-40-released)
- [MSAL.NET 3.0.0-preview](MSAL.NET-3-released)
- [MSAL.NET 2.0.0-preview](msal-net-2-released)
- [Releases](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases)
- [iOS12 Security Advisory](https://github.com/AzureAd/microsoft-authentication-library-for-dotnet/wiki/iOS12)

### Contribute
- [Overview](https://github.com/AzureAd/microsoft-authentication-library-for-dotnet/wiki/Contributing-overview)
  - [Build & test MSAL.NET](https://github.com/AzureAd/microsoft-authentication-library-for-dotnet/wiki/build-and-test)
- [Submitting Bugs and Feature Requests](Submitting-Bugs-and-Feature-Requests)

### FAQ
- [Moving from MSAL 2.x to MSAL 3.x and above](MSAL.NET-2.x-to-MSAL.NET-3.x)
- [Usage of Web browsers](MSAL.NET-uses-web-browser)
- Troubleshooting [Xamarin.Android issues with MSAL](./Troubleshooting-Xamarin.Android-issues-with-MSAL)
- Troubleshooting [Unity issues with MSAL.NET](./Troubleshooting-unity)
- [Install NuGet package from other sources](./Installing-a-nuget-package-from-a-source-other-than-NuGet.org)
- [Getting scopes / consent for several Web APIs](Acquiring-tokens-interactively#how-to-get-consent-for-several-resources)
- [TLS issues](tls-issues)
- [Don't!](do-not)

### Other resources
- [MSAL.NET reference documentation](https://docs.microsoft.com/active-directory/adal/microsoft.identity.client)
- [Azure AD v2.0 Developer guide](https://aka.ms/aadv2)