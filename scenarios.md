# Scenarios

### Introduction

The .NET authentication libraries support scenarios involving:
1. Protecting a Web API 
2. **Acquiring tokens** for a protected Web API.

MSAL.NET is only about the later (2). 

The token can be acquired from a number of **application types**: Web applications, Mobile or Desktop applications, Web APIs, and application running on devices that don't have a browser (or iOT). Applications tend to be separated into two categories:

- Public client applications (Desktop / Mobile) use the [PublicClientApplication](Client-Applications#publicclientapplication) class
- Confidential client applications (Web apps, Web APIs, and daemon applications - desktop or Web). These type of apps use the [ConfidentialClientApplication](Client-Applications#confidentialclientapplication)

MSAL.NET supports acquiring tokens either in the name of a **user**, or, (and only for confidential client applications), in the name of the application itself (for no user)

MSAL.NET supports a number of **platforms** (.NET Framework, .NET Core, Windows 10/UWP, Xamarin.iOS, Xamarin.Android). .NET Core apps can also run on different operating systems (Windows, but also Linux and MacOs). The scenarios can be different depending on the platforms

### The Scenarios

The picture below summarizes the supported scenarios and shows on which platform, and to which Azure AD protocol this corresponds:

![image](https://user-images.githubusercontent.com/13203188/44849863-4e6caf80-ac10-11e8-8e4b-c59452d14ccf.png)

#### Web Application signing in a user and calling a Web API in the name of the user

To protected a Web App (signing in the user) you'll use ASP.NET or ASP.NET Core with the Azure AD security middleware. Under the hood. This involves validating the token which is done by the [IdentityModel extensions for .NET](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki) library, not MSAL.NET

To call the Web API in the name of the user you'll use MSAL.NET ConfidentialClientApplication, leveraging the [Authorization code flow](Acquiring-tokens-with-authorization-codes-on-web-apps), then storing the acquired token in the token cache, and [acquiring silently a token](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/AcquireTokenSilentAsync-using-a-cached-token#recommended-call-pattern-in-web-apps-using-the-authorization-code-flow-to-authenticate-the-user) from the cache when needed. MSAL refreshes the token if needed.

#### Mobile application calling a Web API in the name of the user who's signed-in interactively. 

To call a Web API from a mobile application, you will use MSAL.NET's PublicClientApplication's [interactive](Acquiring-tokens-interactively) token acquisition methods. These interactive methods enable you to control the [sign-in UI experience](Acquiring-tokens-interactively#controlling-the-interactivity-with-the-user-with-the-behavior-parameter-uibehavior), as well as the [location](#controlling-the-location-of-the-dialog-with-the-parent-parameters-uiparent) of the interactive dialog on some platforms.
To enable this interaction, MSAL.NET leverages a [web browser](MSAL.NET-uses-web-browser). There are specificities depending on the mobile platform (UWP](uwp-specificities), [iOS(Xamarin-ios-specificities), [Android](Xamarin-android-specificities)). On iOS and Android, you can even [choose](MSAL.NET-uses-web-browser#by-default-msalnet-supports-a-system-web-browser-on-xamarinios-and-xamarinandroid) if you want to leverage the system browser (the default), or an embedded web browser. You can enable some kind of token cache sharing on iOS

> Some scenarios, involving conditional access related to a device being enrolled require a *broker* (Microsoft Company portal or Microsoft Authenticator) to be installed on a device. MSAL.NET is not yet capable of interacting with these brokers, but this is on the backlog

#### Desktop/service daemon application calling Web API in without a user (in its own name)
This uses MSAL.NET's ConfidentialClientApplication's client credentials acquisition methods

#### Desktop application calling a Web API in the name of the signed-in user

#### Application without a browser, or iOT application calling an API in the name of the user 
after having the user sign-in on another device which has a Web browser

#### Web API calling another downstream Web API in the name of the user for whom it was called
#### Web API calling another API in its own name.
like in the case of a desktop/service daemon application, a daemon Web API uses MSAL.NET's ConfidentialClientApplication's client credentials acquisition methods

