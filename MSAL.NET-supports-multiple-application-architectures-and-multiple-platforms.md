### Why use MSAL.NET ?
MSAL.NET ([Microsoft Authentication Library for .NET](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet)) enables developers of .NET applications to **acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs**. These Web APIs can be the Microsoft Graph, or 3rd party Web APIs. 

### MSAL.NET Supports multiple application architectures
MSAL.NET supports all the possible application topologies including:
- [native client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client)  (mobile/desktop applications) calling the Microsoft Graph in the name of the user, 
- daemons/services or [web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client)  (Web Apps/ Web APIs) calling the Microsoft Graph in the name of a user, or without a user. 

With the exception of:
- [User-agent based client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#user-agent-based-client) which is only supported in JavaScript
-  and getting a token for a Web API which is not the Microsoft Graph.

> Note that calling your own Web API is a work in progress

### MSAL.NET Supports multiple platforms
ADAL.NET supports several platforms:
- .NET Framework,
- [.NET Core](https://www.microsoft.com/net/learn/get-started/windows), 
- [Xamarin](https://www.xamarin.com/) Android, 
- Xamarin iOS,
- [UWP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide)

> Important

Not all the authentication features are available in all platforms, mostly because:
- they would not make sense in those platforms (for instance iOS and Android applications don't support confidential client flows as these platforms cannot guarantee that application secrets would be safe), 
- or because of limitations of the platform itself (for instance .NET Core does not provide UI, and therefore acquisition of tokens requiring user interaction through a Web browser is not possible in .NET Core). 

Most of the pages in the wiki describe the most complete platform (.NET Framework), but, topic by topic, it occasionally calls out differences between platforms.


## MSAL.NET is about acquiring tokens, not protecting an API
MSAL.NET is used to acquire tokens. It's not used to protect a Web API. If you are interested in protecting a Web API with Azure AD, you might want to check out:
- [Azure Active Directory with ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/azure-active-directory/). Note that some of these examples present Web Apps which also call a Web API with ADAL.NET or MSAL.NET
- [active-directory-dotnet-native-aspnetcore-v2](https://github.com/azure-samples/active-directory-dotnet-native-aspnetcore-v2) which demoes calling a ASP.NET Core Web API from a WPF application using Azure AD V2
- The [IdentityModel extensions for .Net](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet) open source library providing middleware used by ASP.NET and ASP.NET Core to protect APIs
