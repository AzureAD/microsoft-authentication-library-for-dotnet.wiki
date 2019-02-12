# MSAL.NET 3.0.0 released

> This page is not complete yet. This is Work in Progress

### Overview
We are excited to announce the release of MSAL.NET 3.0, which has a number of changes, which, we hope, you'll love. This section provides an overview of this article.

- [Why did MSAL move from MSAL 2.x to MSAL 3.x?](#why-did-msal-move-from-2x-to-3x)
  - need for more parameters to construct applications or acquire tokens
  - we heard your feedback. Logger per application.
  - need for extensibility.
  - slight change in the unified cache format to harmonize MSAL's across langages on Windows, Linux and Mac.
- changes in MSAL 3.x
- Introduction of fluent APIs to build the applications and acquire tokens
- detailed list of changes
  - `UIBehavior` was renamed to `Prompt` (breaking change)
  - `ClientApplicationBase` now implements `IClientApplicationBase` and has new members:
    - `AppConfig` of new type `IAppConfig` contains the configuration of the application
    - `UserTokenCache` of new type `ITokenCache` contains the user token cache (for both public and confidential client applications for all flows, but `AcquireTokenForClient`)
    - New fluent API `AcquireTokenSilent` 
  - `ConfidentialClientApplication` has new members:
    - `AppTokenCache` used by `AcquireTokenForClient`
    - five new fluent APIs: `AcquireTokenByAuthorizationCode`, `AcquireTokenForClient`, `AcquireTokenOnBehalfOf`, `GetAuthorizationRequestUrl`, `IByRefreshToken.AcquireTokenByRefreshToken`
  - `PublicClientApplication` and `IPublicClientApplication` have four new fluent APIs: `AcquireTokenByIntegratedWindowsAuth`, `AcquireTokenByUsernamePassword`, `AcquireTokenInteractive`, `AcquireTokenWithDeviceCode`, 
  - New interface `ITokenCache` contains primitives to serialize and deserialize the token cache and set the delegates to react to cache changes
  - `MsalServiceException` now surfaces two new properties:
    - `CorrelationId` which can be useful when you interact with Microsoft support.
    - `SubError` which indicates more details about why the error happened, including hints on how to communicate with the end user.
  - `TokenCacheExtensions` was removed (this is a binary breaking change, but not a source level breaking change)
  - New delegates `TelemetryCallback` and `TokenCacheCallback` can be set at application construction
  - `TokenCacheNotificationArgs` now surfaces an `ITokenCache` instead of a `TokenCache`. This will allow us to provide various token cache implementations in the future
  - New enumerations `AadAuthorityAudience` and `AzureCloudInstance` help you writing applications for sovereign and national clouds, and help you choose the audience for your application.
  - New class `ApplicationOptions` to build an application, for instance from a configuration file
  - New classes `PublicClientApplicationBuilder` and `ConfidentialClientApplicationBuilder` propose a fluent API to instanciate respectively `PublicClientApplication` and `ConfidentialClientApplication` including from configuration files, but also setting per application logging and telemetry, and setting the HttpClient.
  - New interface `IMsalHttpClientFactory` to pass-in the HttpClient to use by MSAL.NET to communicate with Azure AD.
  - New extensibility mechanism to enable public client applications to provide, in a secure way, their own browsing experience to let the user interact with the Azure AD authorize endpoint (advanced). Applications need to implement the `ICustomWebUi` interface and throw `MsalCustomWebUiFailedException` exceptions in case of failure. This can be useful in the case of platforms which don't have yet a Web browser. For instance the Visual Studio Feedback tool is an Electron application which uses this mechanism.

## Why did MSAL move from 2.x to 3.x

This paragraph explains why MSAL.NET's major version number was bumped-up from 2 to 3. If you are new to MSAL.NET or are not interested in the reasons for changing the API, you might want to skip to the new paragraph which explains the changes.

### What could be improved in the MSAL.NET 2.x API

> TODO: discussion about the many overloads, the needs for more, the difficulty to, for instance handle claims 
challenge (through extraQueryParameter, present in one overload, and last parameter, whereas you have no idea
what to set for the previous ones.
> TODO: discussion about the naming
> TODO: discussion about how to configure the app, the confustion authority/endpoint, the need for a doc
 to target sovereign clouds or change the audience

### Need for extensibility

### Unified cache layout format change

The schema of the Unified cache has not changed between MSAL 2.x and MSAL 3.x. This is work which was done between MSAL 1.x and MSAL 2.0 to enable sharing token caches between ADAL and MSAL on the platforms supported by ADAL, and also between MSAL libraries on the platforms. However, we slightly changed the layout format of the token cache on disk to harmonize the file format of MSAL.NET, and MSAL Python and MSAL.Java

### Application configuration got simpler

With MSAL.NET 3.x, we made it much simpler to configure your application. You don't need to choose an override. There is one constructor for PublicClientApplication, and one for ConfidentialClientApplication. They both return a builder, to which you chain properties. When you have all your properties, you call Build() and that's it.

#### Simple scenarios are simple. Complex scenarios remain simple.

If you want to create a desktop application you can do it with the minimum information.

```CSharp
IPublicClientApplication app;
app = PublicClientApplicationBuilder.Create(clientId)
        .Build();
```

By default this application will target Work and School Accounts and Microsoft personal accounts from the Microsoft Azure public cloud.

Now let's assume that your application is a line of business application which is only for your organization, then you can write:
```CSharp
IPublicClientApplication app;
app = PublicClientApplicationBuilder.Create(clientId)
        .WithAadAuthority(AzureCloudInstance.AzurePublic, tenantId)
        .Build();
```

Where it becomes interesting is that programming for national clouds has now become simple: if you want your application to be a multi-tenant application in a national or sovereign cloud, you could write for instance, write:

```CSharp
IPublicClientApplication app;
app = PublicClientApplicationBuilder.Create(clientId)
        .WithAadAuthority(AzureCloudInstance.AzureUsGovernment, AadAuthorityAudience.AzureAdMultipleOrgs)
        .Build();
```

<!--
There is also an override for ADFS
```CSharp
IPublicClientApplication app;
app = PublicClientApplicationBuilder.Create(clientId)
        .WithAdfsAuthority("https://consoso.com/adfs")
        .Build();
```

-->

Finally, if you are an Azure AD B2C developer, you can specify your tenant like this:

```CSharp
IPublicClientApplication app;
app = PublicClientApplicationBuilder.Create(clientId)
        .WithB2CAuthority("https://fabrikamb2c.b2clogin.com/tfp/{tenant}/{PolicySignInSignUp}")
        .Build();
```

Of course there are several overloads of .WithAadAuthority with many different cases. For more information see https://aka.ms/msal-net-application-configuration

The parameters you can set on a public client application builder are:

Parameter | Description
--------- | --------- 
.WithAadAuthority() 7 overrides | Sets the application default authority to an Azure AD authority, with the possibility of choosing the Azure Cloud, the audience, the tenant (tenant ID or domain name), or providing directly the authority URI.
.WithAdfsAuthority(string) | Sets the application default authority to be an ADFS authority
.WithB2CAuthority(string) | Sets the application default authority to be an Azure AD B2C authority.
.WithClientId(string) | overrides the clientID
.WithComponent(string) | Sets the name of the library using MSAL.NET (for telemetry reasons)
.WithDebugLoggingCallback() | If called, the application will call Debug.Write simply enabling debugging traces 
.WithDefaultPlatformLoggingEnabled(bool enabled) | Enables the logging using the default platform mechanism (different on .NET Framework, Android, iOS, …)
.WithEnablePiiLogging(bool enablePiiLogging) | lets you decide if you want to log Personally Identifiable Information.
.WithHttpClientFactory(IMsalHttpClientFactory httpClientFactory) | Enables advanced scenarios such as configuring for an HTTP proxy
.WithLoggingCallback(LogCallback loggingCallback) | Sets the delegate that will be called for logging for this application
.WithLoggingLevel(LogLevel logLevel) | Sets the log level for this application.
.WithRedirectUri(string redirectUri) | Overrides the default redirect Uri. In the case of public client applications, this will be useful for scenarios involving the broker
.WithTelemetryCallback(TelemetryCallback telemetryCallback) | Sets the delegate used to send telemetry.
.WithTenantId(string tenantId) | Overrides the tenant ID.
.WithExtraQueryParameters(IDictionary<string,string> eqp) | Set the application level extra query parameters that will be sent in all authentication request. This is overridable at each token acquisition method level (with the same .WithExtraQueryParameters pattern).

#### You can now configure your application more easily through config files

Now, chances are that you probably have the application configuration in a file, rather than in the code. This is also possible as the application builder can create an application from Options. Here is how:

```CSharp
var app = PublicClientApplicationBuilder.CreateWithApplicationOptions(options)
.Build();
```

    ```CSharp
     public abstract class ApplicationOptions {
          protected ApplicationOptions();
          public AadAuthorityAudience AadAuthorityAudience { get; set; }
          public AzureCloudInstance AzureCloudInstance { get; set; }
          public string ClientId { get; set; }
          public string Component { get; set; }
          public bool EnablePiiLogging { get; set; }
          public string Instance { get; set; }
          public bool IsDefaultPlatformLoggingEnabled { get; set; }
          public LogLevel LogLevel { get; set; }
          public string RedirectUri { get; set; }
          public string TenantId { get; set; }
      }
    ```

##### Example for a .NET or .NET core desktop app (public client application)

Imagine a .NET Core console application which has the following appsettings.json configuration file:

```JSon
{
  "Authentication": {
    "AzureCloudInstance": "AzurePublic",
    "AadAuthorityAudience": "AzureAdMultipleOrgs",
    "ClientId": "ebe2ab4d-12b3-4446-8480-5c3828d04c50"
  },

  "WebAPI": {
    "MicrosoftGraphBaseEndpoint": "https://graph.microsoft.com"
  }
}
```

You have very little code to read this file using the .NET provided configuration framework;

```CSharp
    public class SampleConfiguration
    {
        /// <summary>
        /// Authentication options
        /// </summary>
        public PublicClientApplicationOptions PublicClientApplicationOptions { get; set; }

        /// <summary>
        /// Base URL for Microsoft Graph (it varies depending on whether the application is ran
        /// in Microsoft Azure public clouds or national / sovereign clouds
        /// </summary>
        public string MicrosoftGraphBaseEndpoint { get; set; }

        /// <summary>
        /// Reads the configuration from a json file
        /// </summary>
        /// <param name="path">Path to the configuration json file</param>
        /// <returns>SampleConfiguration as read from the json file</returns>
        public static SampleConfiguration ReadFromJsonFile(string path)
        {
            // .NET configuration
            IConfigurationRoot Configuration;
            var builder = new ConfigurationBuilder()
             .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile(path);
            Configuration = builder.Build();

            // Read the auth and graph endpoint config
            SampleConfiguration config = new SampleConfiguration()
            {
                PublicClientApplicationOptions = new PublicClientApplicationOptions()
            };
            Configuration.Bind("Authentication", config.PublicClientApplicationOptions);
            config.MicrosoftGraphBaseEndpoint = Configuration.GetValue<string>("WebAPI:MicrosoftGraphBaseEndpoint");
            return config;
        }
    }
```

Now to create your application, you will just need to write the following code:

```CSharp
SampleConfiguration config = SampleConfiguration.ReadFromJsonFile("appsettings.json");
var app = PublicClientApplicationBuilder.CreateWithApplicationOptions(config.PublicClientApplicationOptions)
           .Build();
```

and of course, you understand that before the .Build(), you can override your configuration with calls to .WithXXX as seen previously.

##### Case of ASP.NET Core applications

The case of an ASP.NET Core application is similar, except that this time you will use `ConfidentialClientApplicationOptions`, which holds client secrets, in addition to the options you've seen so far.

We made sure that the name of the properties of the Options in MSAL match the name of the properties of the AzureADOptions in ASP.NET Core so that you don't need to write any glue code.

### Calling an AcquireToken method got simpler as well

Once you have your application, you want to acquire tokens. The same kind of pattern was used where you call: 
```CSharp
app.AcquireTokenXXX()
   .WithProperty(property).
   .ExecuteAsync();
```

This means you no longer have plenty of overrides, you can choose the parameters you want to set. Finally all the ExecuteAsync methods can have a CancellationToken argument, making them cancellation.

> TODO: elaborate

### Changes in MSAL.NET 3.x


As seen above, we are proposing the new V3.0 API based on builders side by side with the previous V2.0 APIs (having AcquireTokenXXXAsync, and many overrides of these)

In order to leave you time to migrate to the new API, here is the plan that we propose:
- For the moment both APIs are exposed, and we'd like to get your feedback on them.
- In 3 months, supposing that, like us, you love the new APIs, we'd want to deprecate the old V2.0 API. At that point, if you still use them you'll see warnings encouraging you to move to the new API.
- Then in the next major version of MSAL.NET, the old V2.0 style APIs would disappear, leaving a very simple shape for the API. In the class diagram below, we've hidden the V2.0 style APIs, and that gives you an idea of what the public API could be in the next major release.

![image](https://user-images.githubusercontent.com/13203188/51684356-28471200-1fec-11e9-937a-009f02268aae.png)

### Breaking changes in MSAL.NET 3.x

However, as we were cleaning-up the public API, and simplifying it:
- Some properties of **IClientApplicationBase** and **ClientApplicationBase** did not make sense any longer
- We renamed a type (UIBehavior)

We introduced a small number of breaking changes which, we'd expect, should not affect you too much for most of the scenarios if you use the MSAL 2.x type API.

#### Some properties on Applications now need to be set by builders, and read through the configuration

Some properties in the V2.0 API style were settable after the application construction. The V3 builder style makes the application properties immutable. From MSAL.NET 3.x, if you need to use these properties, you now need to:
- Set them when you are building the application (that is with .With clauses on the application builder)
- Read them from the application's configuration

Here is the detail. They all are held by: 

| Property | Description | Which method of the application builder to user | How to read it?
 --------- | ---------   | ---------   | ---------  
 Component | Identifier of the component (libraries/SDK) consuming MSAL.NET, allowing for disambiguation between MSAL usage by the app vs MSAL usage by component libraries (mostly for telemetry purpose) | `.WithComponent(component)` | `app.AppConfig.Component`
SliceParameters | Used to be a set of custom query parameters that may be sent to the STS for dogfood testing or debugging as a string of segments of the form <c>key=value</c> separated by an ampersand character | `.WithExtraQueryParameters` |
ValidateAuthority | No longer needed | .WithAADAuthority does not require it, .WithB2CAuthority either, .WithAuthority has a Boolean for specific cases | 
RedirectUri  | The redirect URI (also known as Reply URI or Reply URL), is the URI at which Azure AD will contact back the application with the tokens | Set to defaults, or, for client applications, in the constructor. | .WithRedirectUri | app.AppConfig.RedirectUri

#### MSAL.NET 3.x no longer uses SecureString

The recommendation of the .NET team is to avoid using secure strings. They are not that secure (not implemented at the OS level) and are difficult to use in managed code. If you are interested in details, look at this article: [
DE0001: SecureString shouldn't be used](https://github.com/dotnet/platform-compat/blob/master/docs/DE0001.md)

Therefore we are changing the signature of `AcquireTokenByUsernamePasswordAsync` so that the password is now a plain string.

```CSharp
AcquireTokenByUsernamePasswordAsync(IEnumerable<string> scopes,
                                    string username,
                                    string password)
```

#### UIBehavior renamed to Prompt

The UIBehavior was used until MSAL.NET 3.x to specify, in AcquireTokenAsync (interactive) which prompt the application developer wanted to expose to the user. The class was renamed to `Prompt`.

#### Logger and Telemetry are now set per application, and during its construction

Until MSAL.NET 3.0, you used to set the logger 

#### New unified token cache format
    ```CSharp
      public interface ITokenCache {
          void Deserialize(byte[] unifiedState);                      // MSAL V2.0 format
          void DeserializeUnifiedAndAdalCache(CacheData cacheData);   // ADAL V3.0 and MSAL V3.0 format
          void DeserializeV3(byte[] bytes);                           // MSAL V3.0 unified cache format
          byte[] Serialize();                                         // MSAL V2.0 format
          CacheData SerializeUnifiedAndAdalCache();                   // ADAL V3.0 and MSAL V3.0 format
          byte[] SerializeV3();                                       // MSAL V3.0 unified cache format
          void SetAfterAccess(TokenCacheCallback afterAccess);
          void SetBeforeAccess(TokenCacheCallback beforeAccess);
          void SetBeforeWrite(TokenCacheCallback beforeWrite);
      }
    ```