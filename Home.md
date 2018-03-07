MSAL.NET ([Microsoft.Identity.Client](https://www.nuget.org/packages/Microsoft.Identity.Client)) is an authentication library which enables you to acquire tokens from Azure AD, to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). MSAL.NET is available on several .NET platforms (Desktop, Universal Windows Platform, Xamarin Android, Xamarin iOS, Windows 8.1, and .NET Core).

- [Conceptual documentation](#conceptual-documentation)
- [Samples](#samples)
- [FAQ](#FAQ)

## Conceptual documentation
### Getting started with MSAL.NET
1. [Why use MSAL.NET](MSAL.NET-supports-multiple-application-architectures-and-multiple-platforms)? for which application architectures?, and which platforms / target OS?
1. Pre-requisite: you need to [Register your app](Register-your-application-with-Azure-Active-Directory) with Azure Active Directory
1. Type of [Client Applications](Client-Applications): public client applications and confidential client applications
1. [Acquiring Tokens](Acquiring-Tokens) to access a protected API

### Details on the ways to acquire tokens
#### Acquring tokens from cache in any app
- [AcquireTokenSilentAsync](AcquireTokenSilentAsync-using-a-cached-token) enables you to get a previously cached token

#### Acquiring tokens in Desktop/Mobile apps (public client applications)
- [Acquiring a token interactively](Acquiring-tokens-interactively)

#### Acquiring tokens in Web Apps / Web APIs / daemon apps (confidential client applications)
- Acquiring a token for the app (without a user) with [client credential flows](Client-credential-flows) 
- Acquiring a token [on behalf of a user](on-behalf-of) in services to services calls
- Acquiring a token for the signed-in user [by authorization code](Acquiring-tokens-with-authorization-codes-on-web-apps) in Web Apps

### Advanced topics.
- [Handling Exceptions in MSAL](exceptions) in MSAL.Net
- How to customize the [Token cache serialization](token-cache-serialization)
- How to enable diagnostics and [Logging](logging) in MSAL.NET apps

## Samples


## FAQ
- How MSAL.NET uses [Web browsers](MSAL.NET-uses-web-browser) for interactive authentication
- if you have issues with Xamarin.Forms applications leveraging MSAL.NEt please read [Troubleshooting-Xamarin.Android-issues-with-MSAL](./Troubleshooting-Xamarin.Android-issues-with-MSAL)
