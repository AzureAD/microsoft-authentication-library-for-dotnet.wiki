MSAL.NET ([Microsoft.Identity.Client](https://www.nuget.org/packages/Microsoft.Identity.Client)) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). MSAL.NET is available on several .NET platforms (Desktop, Universal Windows Platform, Xamarin Android, Xamarin iOS, Windows 8.1, and .NET Core).

- [Conceptual documentation](#conceptual-documentation)
    - [Getting started with MSAL.NET](#getting-started-with-msalnet)
    - [Details on the ways to acquire tokens](#details-on-the-ways-to-acquire-tokens)
        - [Acquiring tokens from cache in any app](#acquring-tokens-from-cache-in-any-app)
        - [Acquiring tokens in Desktop/Mobile apps (public client applications)](#acquiring-tokens-in-desktopmobile-apps-public-client-applications)
        - [Acquiring tokens in Web Apps / Web APIs / daemon apps (confidential client applications)](#acquiring-tokens-in-web-apps--web-apis--daemon-apps-confidential-client-applications)
    - [Advanced topics.](#advanced-topics)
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

### Advanced topics.
- [Handling Exceptions in MSAL](exceptions) in MSAL.Net
  - [Retry-After](retry-after)
- How to customize the [Token cache serialization](token-cache-serialization)
- How to enable diagnostics and [Logging](logging) in MSAL.NET apps
- [Differences between ADAL.NET and MSAL.NET apps](Adal-to-Msal), and how to migrate and ADAL.NET app to MSAL.NET

## Roadmap
Date | Release | Blog post| Main features
------| ------- | ---------| ---------
*(Not Started)* | *MSAL vFuture* | | Support for WAM on Windows 10, Optional Claims, Note: Managed identity support is now available in Azure Identity in preview, this means all Azure SDK's will have this support built in)
*(Next/In progress)* | [See milestones](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestones) | | Such as: [Netcore 3 Support](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/1398) and [Android Broker Support](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/1402) 
*Releases* | [All releases](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases) |   |
Feb 15th, 2020 | [4.8.2](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/44) | **MSAL 4.8.2** | Fix null ref when `.WithBroker(true)` but no broker installed on iOS device and fix MonoTouchException on iOS 10 and 11 devices [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.8.2)
Jan 20th, 2020 | [4.8.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/44) | **MSAL 4.8.0** | Added proof of possession to MSAL.NET [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.8.0)
Nov 22nd, 2019 | [4.7.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/43) | **MSAL 4.7.1** | Fix unreliable .NET Core interactive authentication with Edge. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.7.1)
Nov 7th, 2019 | [4.7.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/45) | **MSAL 4.7.0** | Add Subject Name + Issuer authentication to the acquire token by authorization code and acquire token by refresh token flows with the WithSendX5C() api on confidential client applications. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.7.0)
Nov 4th, 2019 | [4.6](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/41) | [MSAL.NET 4.6](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/msal-net-4.6) | Improvements to iOS 13 with broker support, to token cache serialiation. Bug fixes
Oct 17th, 2019 | [4.5.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/42?closed=1) | **MSAL 4.5.1** | Fix a `System.TypeInitializationException` in Xamarin.Android from MSBuildExtrasSdk. [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.5.1)
Oct 15th, 2019 | [4.5.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/40?closed=1) | [MSAL 4.5.0](msal-net-4.5) | Improved iOS13 support, Device code flow for MSA, Device code flow for ADFS 2019, service side telemetry for reliability, and bug fixes. 
Sept 21st, 2019 | [4.4.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/38?closed=1) | **MSAL 4.4.0** | Support for Microsoft Authenticator on iOS 13 and bug fixes
August 7th, 2019 | [4.3.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/35) |  [MSAL 4.3.0](msal-net-4.3)  | Broker support for Xamarin iOS and bug fixes
 July 25th, 2019 | [4.2.1](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/milestone/32) |  [MSAL 4.2.0](msal-net-4.2)  | Addressing your feedback on performance improvement, Better error handling, better usability of the API on Xamarin  
July 1st, 2019| [4.1.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3AFixed++milestone%3A4.1+)| [**MSAL 4.1.0**](msal-net-4.1)  | Addressing your feedback, Adding support for client assertions, explicit default redirect URI based on platforms.
June 3rd, 2019  |[4.0.0](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/4.0.0) | [**MSAL 4.0.0** released](msal-net-4) |  Adding ADFS 2019 support, Enabling asynchronous token cache serialization, Enabling interactive token acquisition on .NET Core (through the OS browser), including on Linux and Mac, improving telemetry customization
April 30th 2019 | **MSAL 3.0.8** |[3.0.8](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.8) | Bug fixes - General Availability of MSAL.NET
April 19th 2019 | MSAL 3.0.6-preview |[3.0.6-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.6-preview) | Bug fixes
April 17th 2019 | MSAL 3.0.5-preview |[3.0.5-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.5-preview)| Bug fixes
April 12th 2019 | MSAL 3.0.4-preview |[3.0.4-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.4-preview)| Improving the usability of AcquireTokenInteractive by not requiring the parent activity or window as a mandatory parameters, but adding .WithParentActivityOrWindow which is strongly typed (this is a breaking change)
April 8th 2019 | MSAL 3.0.3-preview |[3.0.3-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.3-preview)| Support for B2C custom domaines, removing the MSALv2 API, bug fixes
March 25th 2019 | MSAL 3.0.2-preview |[3.0.2-preview](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/3.0.2-preview)| UI hang bug fixed
March 21st 2019 | MSAL 3.0.1-preview | [MSAL.NET-3.0.1](msal-net-3.0.1)| Bug fixes on MSAL 3.0.0-preview and addressing feedback on MSAL 3.0.0-preview
Feb 27th 2019 | MSAL 3.0.0-preview | [MSAL.NET-3-released candidate blog post](https://aka.ms/msal-net-3x) | Simplified API using the builder pattern enables more control at object construction (HttpClientFactory), and when acquiring a token. If you are curious to get a peek at the work you can find the changes in the [devx3 branch](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/tree/dev3x)
Feb 21st 2019 | MSAL 2.7.1| [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/2.7.1)  | Adding support for b2c domains in sovereign clouds. Better surfacing HTTP issues (including timeouts)
Jan 16th 2019 | MSAL 2.7.0| [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases)  | Adding support for Xamarin.MacOS, easier migration from ADAL v2 to MSAL (AcquireTokenFromRefreshTokenAsync), 3 bug fixes on Xamarin, Support for SourceLink for easy debugging including into MSAL's code.
Dec 18th 2019 | MSAL 2.6.1-preview | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases/tag/2.6.1)  | Bug fix in the case of multi-authorities
Dec 13th 2018 | MSAL 2.6.0-preview | [Blog post MSAL.NET 2.6.0 released](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/MSAL.NET-2.6.0-released) | MSAL.NET helps building multi-platforms apps, improved experience for B2C policies that should not require selecting the account: EditProfile and ResetPassword, bug fixes
Nov 20th 2018   | MSAL 2.5.0-preview | [MSAL 2.5.0-preview](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/MSAL-v2.5.0) | Improved testability for apps, improved support Azure AD, including b2clogin.com, improved used in disconnected mode.
Nov 9th 2018   | MSAL 2.4.0-preview | [MSAL 2.4.0-preview](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/MSAL-v2.4.0) | Bug fixes, support for more browsers on Android.iOS
Oct 26th 2018   | MSAL 2.3.1-preview | [Hotfix release 2.3.1-preview](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/MSAL-v2.3.1) | Fix for device code flow where server is now expecting device_code as the body parameter
Oct 19th 2018   | MSAL 2.3.0-preview | See [2.3.0-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/MSAL-v2.3.0) | Bug fixes (e.g. [#1277](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/issues/1277)), Exposed Error codes in the public API, Device Code Flow support to iOS and Android
Oct 17th 2018   | MSAL 2.2.1-preview | See [2.2.1-preview release](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/releases/tag/MSAL-v2.2.1) | Bug fixes on top of MSAL 2.2.0, improvement of error messages
Oct 5th 2018 | *MSAL 2.2.0-preview* | [Blog post](MSAL.NET-2.2.0-released) | Support for [Device Code Flow](Device-Code-Flow), Improved [WebView for iOS 12 and iOS11](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/MSAL.NET-uses-web-browser#by-default-msalnet-supports-a-system-web-browser-on-xamarinios-and-xamarinandroid), support for [Retry-After](retry-after) (and generally exposing `HttpResponseHeaders` in `MsalServiceException`), and bug fixes for UWP and Xamarin.iOS apps.
Sept 27th, 2018 | MSAL 2.1.0-preview | [Blog post](MSAL-.NET-2.1-released) | Adds support for [Integrated Windows Authentication](https://aka.ms/msal-net-iwa) and [Username/Password](https://aka.ms/msal-net-up) in the .NET Framework and .NET Core platforms.
Aug 28th, 2018 | MSAL v2.0.0-preview | [Blog post about ADAL.NET 4.0.0-preview and MSAL.NET 2.0.0-preview](https://aka.ms/adal-4-msal-2-preview) | Common cache format for ADAL.NET and MSAL.NET so that you can upgrade your ADAL V3. or ADAL V4. applications to MSAL.NET and keep the SSO state. See [Changes in MSAL.NET from 1.x to 2.x](msal-net-2-released)
Feb 2nd, 2018 | MSAL.NET 1.1.2-preview | [ADAL.NET 3.19.4 and MSAL 1.1.2-preview released](adalnet_3_19) | Fixes reference issues for Xamarin Android 
Jan 6th, 2018 | MSAL.NET 1.1.1-preview| | Support for conditional access, full support for certificates on .NET 4.7, changes for GDPR and bug fixes
May 9th, 2017 | MSAL 1.1.0-preview | [Azure AD at Microsoft Build 2017](https://cloudblogs.microsoft.com/enterprisemobility/2017/05/10/azure-active-directory-at-microsoft-build-2017/) | Support for .NET Standard, client certificate assertion in .NET Core. System web browsers in iOS/Android

For previous, or intermediate releases, see [releases](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/releases). See also [Semantic versioning - API change management](Semantic-versioning.-API-change-management) to understand changes in MSAL.NET public API, and [ADAL Release Cadence](msal-release-cadence) to understand when MSAL.NET is released

## Samples

At the bottom of each article for a given flow, you will find a table of samples relevant for this flow.

See also [Azure AD v2.0 samples by scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-code-samples). All the .NET | ASP.NET | .NET Core | ASP.NET Core samples which acquire tokens leverage MSAL.NET

## FAQ
- How MSAL.NET uses [Web browsers](MSAL.NET-uses-web-browser) for interactive authentication
- if you have issues with Xamarin.Forms applications leveraging MSAL.NET please read [Troubleshooting-Xamarin.Android-issues-with-MSAL](./Troubleshooting-Xamarin.Android-issues-with-MSAL)
