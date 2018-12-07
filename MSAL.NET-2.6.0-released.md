## MSAL.NET 2.6.0-preview released

Since [MSAL.NET 2.2.0 released](MSAL.NET-2.2.0-released), there were a number of releases improving MSAL.NET based on your feedback but the changes were mainly communicated with the release notes. With MSAL.NET 2.6.0, we are getting one step further to our goal of removing the -preview tag on MSAL.NET. We thought it was useful to update you on the progress made.

### MSAL.NET helps you build multi-platform applications more easily

#### Building a reusable library supporting several platforms is not easy

MSAL.NET [supports multiple platforms](MSAL.NET-supports-multiple-application-architectures-and-multiple-platforms#msalnet-supports-multiple-platforms). When you want to write applications working on several platforms, you will probably create a library targeting the MSAL.NET **.NET Standard 1.3** platform. The problem is that, in the case of multi-target projects, the assembly actually used by .NET is different:
- at coding or build time (IDE, msbuild)
- and at runtime (CLR). 

The picture below shows the case of a .NET Core application and an Android application which reference a shared code library targeting the .NET standard platform.

![](https://github.com/bgavrilMS/Test/blob/master/netstandard.png?raw=true)

If you are interested in learning more about what is .NET standard, how .NET resolves platforms, what it means to build against .NET standard and what happens at runtime, read [Understanding multi targetting and NetStandard](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Understanding-multi-targetting-and-NetStandard).

#### Before MSAL.NET 2.6.0

Until MSAL.NET 2.6.0, there were differences between the public API surface exposed in different platforms (that is fine), but also with the public API of the .NET standard platform. When you were developing shared code libraries, you were hit by two kind of issues:

- The concrete platforms could have more APIs than .NET standard, which was making your life difficult: You basically had to create multi-platform projects yourself, and use conditional compilation. 
- Also because the edit/build time and runtime assembly resolution is different, and the public API was different, you could get, at runtime, and on some platforms only, a `MethodNotImplementedException`, whereas your code was building fine. Debugging these exceptions was also difficult as the exceptions were not actionable
 
#### MSAL.NET 2.6.0 brings a more rational .NET standard public API, actionable exceptions.

With MSAL.NET 2.6.0, the public API of the .NET Standard platform was re-thought so that you can more easily build cross-platform libraries:

- The public API was introduced each time it made sense for you to use it in the .NET standard assembly.
- In the case of methods that do not make sense in some platforms, either they do nothing, or they throw a meaningful and actionable `PlatformNotSupportedException`, which has an aka.ms link to MSAL.NET conceptual documentation.

The following table summarizes the cases when you can have a PlatformNotSupportedException if you have use a particular API in a .NET standard 1.3 application, depending on the actual platform for the app.

If you attempt to use at runtime | in an app of the following plaforms | you'll get a PlatformNotSupportedException with the following message
--- | --- | ---
any confidential client API ([ConfidentialClientApplication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.confidentialclientapplication?view=azure-dotnet), [ClientCredential](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.clientcredential?view=azure-dotnet), [ClientAssertionCertificate](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.clientassertioncertificate?view=azure-dotnet) | Xamarin.iOS, Xamarin.Android, UWP | Confidential Client flows are not available on mobile platforms. See https://aka.ms/msal-net-confidential-availability for details
[IWA*](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.ipublicclientapplication.acquiretokenbyintegratedwindowsauthasync?view=azure-dotnet) | non-Windows platforms (iOS, Android) | Integrated Windows Authentication is not supported on this platform. For details about this authentication flow, please see https://aka.ms/msal-net-iwa"
The overload of  [IWA*](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.ipublicclientapplication.acquiretokenbyintegratedwindowsauthasync?view=azure-dotnet) without username | .NET Core | This overload of AcquireTokenByIntegratedWindowsAuthAsync is not suppored on .net core because MSAL cannot determine the username (UPN) of the currently logged in user. Please use the overload where you pass in a username (UPN). For more details see https://aka.ms/msal-net-iwa
The constructor of [PublicClientApplication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.publicclientapplication.-ctor?view=azure-dotnet#Microsoft_Identity_Client_PublicClientApplication__ctor_System_String_System_String_Microsoft_Identity_Client_TokenCache_) taking a TokenCache parameter | Xamarin.iOS, Xamarin.Android, UWP | You should not use this constructor that takes in a TokenCache object on mobile platforms. This constructor is meant to allow applications to define their own storage strategy on .net desktop and .net core. On mobile platforms, a secure and performant storage mechanism is implemeted by MSAL. For more details about custom token cache serialization, visit https://aka.ms/msal-net-serialization
The [methods](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.tokencacheextensions?view=azure-dotnet) enabling customization of token cache serialization | Xamarin.iOS, Xamarin.Android, UWP | You should not use these TokenCache methods object on mobile platforms. They meant to allow applications to define their own storage strategy on .net desktop and .net core. On mobile platforms, a secure and performant storage mechanism is implemeted by MSAL. For more details about custom token cache serialization, visit https://aka.ms/msal-net-serialization
Any constructor of UIParent | .NET Core | Interactive Authentication flows are not supported on .net core. Consider using Device Code Flow https://aka.ms/msal-device-code-flow or Integrated Windows Auth https://aka.ms/msal-net-iwa
AcquireTokenAsync | .NET Core | On .NET Core, interactive authentication is not supported. Consider using Device Code Flow https://aka.ms/msal-net-device-code-flow or Integrated Windows Auth https://aka.ms/msal-net-iwa
overloads of AcquireTokenAsync without UIParent | Xamarin.Android | To enable interactive authentication on Android, please call an overload of AcquireTokenAsync that takes in an UIParent object, which you should initialize to an Activity. See https://aka.ms/msal-interactive-android for details.

(*) IWA = AcquireTokenByIntegratedWindowsAuthAsync (abbreviated so that the table keeps being readable)

In some cases, the .NET standard 1.3 assembly can also be used at runtime. This is for instance the case if the application you are building is for a platform that MSAL.NET does not support explicitly (Xamarin.Mac, Unity, Mono), or old frameworks (Windows Phone, Windows Phone Silverlight). In that case things should mostly work fine except that we are not testing them. We also give you a meaningfull explanation if you use this API:

If you attempt to use at runtime | in an app of non-explicitly supported platform (therefore defaulting to .NET Standard 1.3 runtime) | you'll get a PlatformNotSupportedException with the following message
--- | --- | ---
 Constructor of UIParent | .NET Core | Interactive Authentication flows are not supported on .net core. Consider using Device Code Flow https://aka.ms/msal-device-code-flow or Integrated Windows Auth https://aka.ms/msal-net-iwa"

There are also cases where your .NET Standard 1.3 common code library calls AcquireTokenSync (interactive). This is allowed, however, in that particular case, you also need to reference MSAL.NET from the application assembly itself (referencing it from the common code library is not enough). In that case you'll get a meaningfull PlatformNotSupportedException with the following text: Possible Cause: If you are using an XForms app, or generally a netstandard assembly make sure you add a reference to Microsoft.Identity.Client.dll from each platform assembly (e.g. UWP, Android, iOS), not just from the common netstandard assembly.

#### MSAL.NET 2.6.0 brings reference assemblies.

The MSAL.NET nuget package also now contains, in addition to platform assemblies (let's say implementation assemblies, the ones used at runtime) a set of corresponding reference assemblies, which are used at edit and build time. Think of reference assemblies as kind of interface assemblies: they have the .NET metadata, but not the IL body.


### Better support for Azure AD B2C

#### MSAL.NET now supports b2clogin.com (from 2.5.0)

#### Improved experience with EditProfile, ResetPassword and other policies where the user should not re-sign-in

### Improved support for non-connected mode

### Improved error messages

### Notable bug fixes (HasStateChanged)