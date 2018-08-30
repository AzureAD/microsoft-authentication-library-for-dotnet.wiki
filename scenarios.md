# Scenarios

### Introduction

The .NET authentication libraries support scenarios involving protecting a Web API and **acquiring tokens** for a protected Web API. MSAL.NET is about the later. 

The token can be acquired from a number of **application types**: Web applications, Mobile or Desktop applications, Web APIs, and application running on devices that don't have a browser (or iOT)

MSAL.NET supports acquiring tokens either in the name of a **user**, or in the name of no user (that is in the name of the application itself)

MSAL.NET supports a number of **platforms** (.NET Framework, .NET Core, Windows 10/UWP, Xamarin.iOS, Xamarin.Android). .NET Core apps can also run on different operating systems (Windows, but also Linux and MacOs). The scenarios might be different depending on the platforms

### The Scenarios

#### Web Application signing in a user and calling a Web API in the name of the user

The protection of the Web App (signing in the user) is done by ASP.NET / ASP.NET Core leveraging the [IdentityModel extensions for .NET]() library, not MSAL.NET

Calling the Web API in the name of the user is done using MSAL.NET ConfidentialClientApplication, leveraging the authorization code flow, then storing the acquired token in the token cache, and using the token from the cache when needed using the silent token acquisition method which also silently refresh the token if needed


#### Mobile application calling a Web API in the name of the user who's signed-in interactively. 
This uses MSAL.NET's PublicClientApplication's interactive token acquisition methods. There are specificities depending on the mobile platform (UWP, iOS, Android).
- Desktop/service daemon application calling Web API in without a user (in its own name)
  - this uses MSAL.NET's ConfidentialClientApplication's client credentials acquisition methods
- Desktop application calling a Web API in the name of the signed-in user
- application without a browser, or iOT application calling an API in the name of the user after having the user sign-in on another device which has a Web browser
- Web API calling another downstream Web API in the name of the user for whom it was called
- Web API calling another API in its own name.
  - like in the case of a desktop/service daemon application, a daemon Web API uses MSAL.NET's ConfidentialClientApplication's client credentials acquisition methods

The picture below summarizes these scenarios

![image](https://user-images.githubusercontent.com/13203188/44849863-4e6caf80-ac10-11e8-8e4b-c59452d14ccf.png)