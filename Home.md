MSAL.NET ([Microsoft.Identity.Client](https://www.nuget.org/packages/Microsoft.Identity.Client)) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). MSAL.NET is available on several .NET platforms (Desktop, Universal Windows Platform, Xamarin Android, Xamarin iOS, Windows 8.1, and .NET Core).

- [Getting Started](#conceptual-documentation)
    - [Getting started with MSAL.NET](#getting-started-with-msalnet)
    - [Details on the ways to acquire tokens](#details-on-the-ways-to-acquire-tokens)
    - [Advanced topics](#advanced-topics)
    - [Testimonials](#testimonials)
- [Roadmap](#roadmap)
- [Samples](#samples)
- [FAQ](#faq)

## Conceptual documentation
### Getting started with MSAL.NET
1. What are the authentication [scenarios](scenarios), [why use MSAL.NET](MSAL.NET-supports-multiple-application-architectures-and-multiple-platforms)? for which application architectures?, and which platforms / target OS?
1. Pre-requisite: you need to [Register your app](Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
1. Type of [Client Applications](Client-Applications): public client applications and confidential client applications
1. [Acquiring Tokens](Acquiring-Tokens) to access a protected API

### Details on the ways to acquire tokens
#### Acquiring tokens from cache in any app
- [AcquireTokenSilentAsync](AcquireTokenSilentAsync-using-a-cached-token) enables you to get a previously cached token

#### Acquiring tokens in Desktop/Mobile apps (public client applications)
- [Acquiring a token interactively](Acquiring-tokens-interactively) enables the application to acquire a token after authenticating the user through an interactive sign-in. There are specificities, though depending on the platforms ([Xamarin Android](Xamarin-android-specificities), [Xamarin iOS](Xamarin-ios-specificities), or [UWP](uwp-specificities))
- Acquiring a token silently, on a Windows domain or AAD joined machine with [Integrated Windows Authentication](https://aka.ms/msal-net-iwa), or by using [Username/passwords](https://aka.ms/msal-net-up) (not recommended)
- Acquiring a token on a text only device, by directing the user to sign-in on another device, by leveraging the [Device Code Flow](https://aka.ms/msal-net-device-code-flow)

#### Acquiring tokens in Web Apps / Web APIs / daemon apps (confidential client applications)
- Acquiring a token for the app (without a user) with [client credential flows](Client-credential-flows) 
- Acquiring a token [on behalf of a user](on-behalf-of) in services to services calls
- Acquiring a token for the signed-in user [by authorization code](Acquiring-tokens-with-authorization-codes-on-web-apps) in Web Apps

### Advanced topics
- [Handling Exceptions in MSAL](exceptions) in MSAL.Net
  - [Retry-After](retry-after)
- How to customize the [Token cache serialization](token-cache-serialization)
- How to enable diagnostics and [Logging](logging) in MSAL.NET apps
- [Differences between ADAL.NET and MSAL.NET apps](Adal-to-Msal), and how to migrate and ADAL.NET app to MSAL.NET

### Testimonials
We've seen a lot of successful ADAL to MSAL migrations from a wide variety of partner teams. We provide [migration documentation](https://docs.microsoft.com/azure/active-directory/develop/msal-net-migration), and will assist with the migration as much as possible, if needed. Here are some testimonials from our happy partner teams! 

“The Azure Portal had a mighty task of migrating from ADAL to MSAL with the constraint of maintaining the current Auth architecture. The MSAL team followed a very systematic migration process. They understood the Azure Portal's auth architecture, recommended solutions that fit in the current architecture. Following those guidelines, the Portal team was able to build a successful prototype, both teams did a final design review and eventually the changes were formalized for production. All questions, issues and blockers that came along the way were dealt with in a timely manner and with great patience and communication. Eventually the Azure Portal was able to successfully migrate from ADAL to MSAL without causing any outages in production.” 
_-Akshay, Azure Portal Team_

“Our success rate went up about 8% overall but the biggest gain was for Android with over 10% gain thanks to the added support for broker scenarios.” 
_– Benoit, Azure Mobile App_

"Converting Visual Studio from ADAL to MSAL has allowed us to better support Conditional access and Multi-factor authentication. Converting Visual Studio from ADAL to MSAL was made possible through the great support of the MSAL team. MSAL provides us a path forward for accessing new AAD features which benefit our customers."
_- Chris, Visual Studio_

## Roadmap
Date | Release | Blog post| Main features
------| ------- | ---------| ---------
*(Not Started)* | *MSAL Future* | | Optional Claims, Note: Managed identity support is now available in Azure Identity in preview, this means all Azure SDK's will have this support built in)
*(Next/In progress)* | [See milestones](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestones) | | 
*Releases* | [All releases](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases) |   |
May 11th, 2021 | [4.31.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.31.0) | [MSAL 4.31.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.31.0) | Additional metrics in `AuthenticationResultMetadata`, option to hide iOS security prompt for system browser, WAM related fixes.
April 27th, 2021 | [4.30.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.30.1) | [MSAL 4.30.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.30.1) | MSAL.NET encodes data correctly when communicating with Android broker.
April 22nd, 2021 | [4.30.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.30.0) | [MSAL 4.30.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.30.0) | PKCE support during confidential client auth code flow and bug fixes. Partitioned token serialization cache for client credential flow
March 23rd, 2021 | [4.28.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.28.1) | [MSAL 4.28.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.28.1) | MSAL.NET now honors the `shouldClearExistingCache` when deserializing a null or empty blob.
February 19th, 2021 | [4.28.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/75?closed=1) | [MSAL 4.28.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.28) | A modern embedded browser on all platforms, helpers methods for public client apps.
February 19th, 2021 | [4.27.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/74?closed=1) | [MSAL 4.27.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.27.0) | Updated communication mechanism used in brokered authentication on Android to improve reliability and avoid power optimization issues
February 10th, 2021 | [4.26.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/73?closed=1) | [MSAL 4.26.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.26.0) | Added support for MSA-passthrough with WAM. Bug fixes.
January 20th, 2021 | [4.25.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/72?closed=1) | [MSAL 4.25.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.25.0) | Improvements to WAM and regional auth. WAM support moved to `Microsoft.Identity.Client.Desktop` package. Bug fixes.
December 4th, 2020 | [4.24.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/70?closed=1) | [MSAL 4.24.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.24.0) | Cache performance improvement, more telemetry and bug fixes.
November 24th, 2020 | [4.23.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/68?closed=1) | **MSAL 4.23.0** | WAM support for .NET classic. PoP on confidential client applications, removal of reference assemblies + bug fixes.
October 27th, 2020 | [4.22.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/67?closed=1) | **MSAL 4.22.0** | WAM support for UWP + bug fixes.
October 19th, 2020 | [4.21.1]() | **MSAL 4.21.1** | Fix the URI for IMDS regional auth. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.21.1) |
October 2020 | [4.21.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/65?closed=1) | **MSAL 4.21.0** | Bug fix for AuthenticationResult backwards compatibility. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.21.0) |
October 2020 | [4.20.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/62?closed=1) | **MSAL 4.20.0** | Expose configured certificate on Confidential Client Applications & experimental WAM integration, plus bug fixes. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.20.0) |
September 25th, 2020 | [4.19.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/64?closed=1) | **MSAL 4.19.0** | Added telemetry data for the detected region in MSAL. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.19.0) |
September 9th, 2020 | [4.18.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/60?closed=1) | **MSAL 4.18.0** | Added Proof of Possession support for confidential clients. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.18.0) |
August 5th, 2020 | [4.17.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/61?closed=1) | **MSAL 4.17.1** | Bug fixes involving the on behalf of flow (Web APIs calling downstream web apis). See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.17.1) |
July 27th, 2020 | [4.17.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/58?closed=1) | **MSAL 4.17.0** | New TokenSource enum + Bug fixes. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.17.0) |
July 9th, 2020 | [4.16.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/59?closed=1) | **MSAL 4.16.1** | Bug fixes. See [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.16.1) |
July 7th, 2020 | [4.16.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/56?closed=1) | **MSAL 4.16.0** | TokenCacheNotificationArgs now exposes two new properties SuggestedCacheKey and HasToken, making it easier to write token cache serialization for confidential client applications, Bug [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.16.0) |
June 18th, 2020 | [4.15.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/53?closed=1) | **MSAL 4.15.0** | Improvements to MSAL's brokered authentication, MSAL now targets the latest AndroidX SDKs, Bug fixes [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.15.0) |
May 19th, 2020 | [4.14.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/55) | **MSAL 4.14.0** | MSAL no longer calls the OIDC metadata endpoint, client throttling support is extended, bug fixes [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.14.0) |
May 5th, 2020 | [4.13.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/54?closed=1) | **MSAL 4.13.0** | Client throttling, device authentication on desktop on Windows < 10, bug fixes. [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.13.0) |
April 24th, 2020 | [4.12.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/51?closed=1) | **MSAL 4.12.0** | IWA simpler on .NET Core, Simpler scope parameter, bug fixes. [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.12.0) |
Apr 4th, 2020 | [4.11.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/52?closed=1) | **MSAL 4.11.0** | MSAL.NET will now remove accounts from the cache that have expired refresh tokens. [Release Notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.11.0) |
Mar 18th, 2020 | [4.10.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/48?closed=1) | **MSAL 4.10.0** | MSAL.NET now allows configuration of the instance metadata end-point. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.10.0)| 
Mar 5th, 2020 | [4.9.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/46) | **MSAL 4.9.0** | [Android Broker Support](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/1402)  and client capabilities [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.9.0)
Feb 15th, 2020 | [4.8.2](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/44) | **MSAL 4.8.2** | Fix null ref when `.WithBroker(true)` but no broker installed on iOS device and fix MonoTouchException on iOS 10 and 11 devices [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.8.2)
Jan 20th, 2020 | [4.8.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/44) | **MSAL 4.8.0** | Added proof of possession to MSAL.NET [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.8.0)
Nov 22nd, 2019 | [4.7.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/43) | **MSAL 4.7.1** | Fix unreliable .NET Core interactive authentication with Edge. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.7.1)
Nov 7th, 2019 | [4.7.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/45) | **MSAL 4.7.0** | Add Subject Name + Issuer authentication to the acquire token by authorization code and acquire token by refresh token flows with the WithSendX5C() api on confidential client applications. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.7.0)
*History* |  |  | [Memory lane](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Roadmap-History) 
 

For previous, or intermediate releases, see [releases](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases). See also [Semantic versioning - API change management](Semantic-versioning.-API-change-management) to understand changes in MSAL.NET public API, and [ADAL Release Cadence](msal-release-cadence) to understand when MSAL.NET is released

## Samples

At the bottom of each article for a given flow, you will find a table of samples relevant for this flow.

See also [Azure AD v2.0 samples by scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-code-samples). All the .NET | ASP.NET | .NET Core | ASP.NET Core samples which acquire tokens leverage MSAL.NET

## FAQ
- How MSAL.NET uses [Web browsers](MSAL.NET-uses-web-browser) for interactive authentication
- if you have issues with Xamarin.Forms applications leveraging MSAL.NET please read [Troubleshooting-Xamarin.Android-issues-with-MSAL](./Troubleshooting-Xamarin.Android-issues-with-MSAL)
