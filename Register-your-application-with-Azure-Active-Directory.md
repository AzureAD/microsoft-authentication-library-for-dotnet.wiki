### Registering your application with the Microsoft identity platform for developers.
Before using MSAL.NET you will have to [register your applications](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#application-registration) with the Microsoft Identity platform for developers (formally named Azure AD v2.0)

Azure AD currently supports several kinds of applications, depending on what type of users they target:
- Azure AD v1.0 applications that allow users to sign-in with their work and school account use [ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki#documentation) and need to be registered in the Azure portal ([https://portal.azure.com](https://portal.azure.com/)). 
- Azure AD v2.0 applications that allow users to sign-in with either their work and school accounts or their personal accounts use [MSAL.NET](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet), which is a different library currently in preview. At the moment, the applications need to be registered in a different portal https://apps.dev.microsoft.com, unless they are Azure AD B2C applications.

#### More information about Azure AD v2.0 application registration
If you are not familiar with v2.0 application registration, you might want to follow the following tutorials: 
- [Call the Microsoft Graph API from a Windows Desktop app](https://docs.microsoft.com/en-us/azure/active-directory/develop/guidedsetups/active-directory-windesktop). 
- [Add sign-in with Microsoft to an ASP.NET web app](https://docs.microsoft.com/en-us/azure/active-directory/develop/guidedsetups/active-directory-aspnetwebapp)

Reading the following article will also be valuable: [Type of Apps in the v2.0 endpoint](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-flows)

#### Choosing between ADAL.NET (Azure AD v1.0) and MSAL.NET (Azure AD v2.0)
The picture below shows the scenarios where you want to use MSAL.NET: 
when you want the users of the application to sign-in with Azure AD (work and school accounts), Microsoft (personal) accounts (MSA) or [Azure AD B2C](aka.ms/aadb2c). 
![image](https://user-images.githubusercontent.com/13203188/37057063-1076865a-217e-11e8-862b-e2211642175d.png)

However, you still need to use ADAL.NET if your application needs to sign-in users with Active Directory Federation Services ([ADFS](https://docs.microsoft.com/en-us/windows-server/identity/active-directory-federation-services))

Also, before choosing to use MSAL.NET you might want to read [Should I use the v2.0 endpoint?](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-limitations); in particular, the restrictions as of today.

#### Moving from apps using ADAL.NET (Azure AD v1.0) to using MSAL.NET (Azure AD v2.0)
If you are already familiar with the v1.0 endpoint (and ADAL.NET), you might want to read [What's different about the v2.0 endpoint?](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-compare)

See also [ADAL.NET to MSAL.NET](adal-to-msal), which explains how to port an application using ADAL.NET to MSAL.NET

> Note that MSAL is work in progress.
