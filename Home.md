MSAL.NET ([Microsoft.Identity.Client](https://www.nuget.org/packages/Microsoft.Identity.Client)) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). MSAL.NET is available on several .NET platforms (Desktop, Universal Windows Platform, Xamarin Android, Xamarin iOS, Windows 8.1, and .NET Core).

## Conceptual documentation
### Getting started with MSAL.NET
- Supported application architectures, and platforms, and [Why use MSAL.NET?](MSAL.NET-supports-multiple-application-architectures-and-multiple-platforms)
- Pre-requisite: you need to [Register your app with AAD](Register-your-application-with-Azure-Active-Directory)
- Type of [Client Applications](Client-Applications) (public client applications and confidential client applications)
- [Acquiring Tokens](Acquiring-Tokens) to access a protected API

### All the ways of acquiring tokens
#### In any app Apps
- [AcquireTokenSilentAsync](AcquireTokenSilentAsync-using-a-cached-token) enables you to get a previously cached token

#### In Desktop/Mobile apps (public client applications)
- [Acquiring a token interactively](Acquiring-tokens-interactively)

#### In Web Apps / Web APIs / daemon apps (confidential client applications)
- [Acquiring a token for the app](Client-credential-flows) (for no user)
- [Acquiring a token on behalf of a user](on-behalf-of) in services to services calls
- [Acquiring a token by authorization code](Acquiring-tokens-with-authorization-codes-on-web-apps) in Web Apps

### Advanced topics
- [Exceptions in MSAL](exceptions) in MSAL.Net
- How to customize the [Token cache serialization](token-cache-serialization)
- How to enable diagnostics and [Logging](logging) in MSAL.NET apps

## Samples


## FAQ
- How MSAL.NET uses [Web browsers](MSAL.NET-uses-web-browser) for interactive authentication
- if you have issues with Xamarin.Forms applications leveraging MSAL.NEt please read [Troubleshooting-Xamarin.Android-issues-with-MSAL](./Troubleshooting-Xamarin.Android-issues-with-MSAL)
