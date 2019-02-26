> This page is about MSAL.NET 3.x. 
> - For client applications in MSAL.NET 2.x, see [Clients applications](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Client-Applications). For a summary of the differences see https://aka.ms/msal-net-msal-2-released
> - For client applications in MSAL.NET 1.x, see [Clients applications in MSAL.NET 1.x](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Client-Applications-in-MSAL-1.x). For a summary of the differences see https://aka.ms/msal-net-msal-2-released

## Public Client and Confidential Client applications 

Contrary to ADAL.NET (which proposes the notion of [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/AuthenticationContext:-the-connection-to-Azure-AD), which is a connection to Azure AD), MSAL.NET, proposes a clean separation between public client applications, and [confidential client applications](https://tools.ietf.org/html/rfc6749):
- **Confidential client applications** are typically applications which run on servers (Web Apps, Web API, or even service/daemon applications). They are considered difficult to access, and therefore capable of keeping an application secret. Confidential clients are able to hold configuration time secrets. Each instance of the client has a distinct configuration (including clientId and secret). These values are difficult for end users to extract. A web app is the most common confidential client. The clientId is exposed through the web browser, but the secret is passed only in the back channel and never directly exposed. 

   Confidential client apps:

   ![image](https://user-images.githubusercontent.com/13203188/53402109-60f25680-39b1-11e9-868a-0dcad865cb31.png) ![image](https://user-images.githubusercontent.com/13203188/53402132-6ea7dc00-39b1-11e9-8c59-79d39e38f6bd.png) ![image](https://user-images.githubusercontent.com/13203188/53402143-74052680-39b1-11e9-9c8e-57cdca0a9c1d.png)



- On the contrary **public client applications** are typically applications which run on devices (phones for instance) or desktop machines. They are not trusted to safely keep application secrets, and therefore access Web APIs in the name of the user only (they only support public client flows). Public clients are unable to hold configuration time secrets, and as a result have no client secret

  Public client applications:

  ![image](https://user-images.githubusercontent.com/13203188/53402429-05749880-39b2-11e9-809e-d29f38a77bff.png)  ![image](https://user-images.githubusercontent.com/13203188/53402444-0a394c80-39b2-11e9-9b0c-2a71eb2ac819.png)
  ![image](https://user-images.githubusercontent.com/13203188/53403025-1f62ab00-39b3-11e9-9597-af6fd420a61f.png)

MSAL.NET defines ``IPublicClientApplication`` interfaces for public client and ``IConfidentialClientApplication`` for confidential client applications, as well as a base interface ``IClientApplicationBase`` for the contract common to both types of applications.

![image](https://user-images.githubusercontent.com/13203188/53404448-04456a80-39b6-11e9-967b-51399ecdfbdb.png)

*Simplified view of the application interfaces (hiding the MSAL.NET V2 APIs, presenting only the MSAL.NET V3 APIs)*

### High level commonalities and differences

It's immediately obvious that:
- Both kinds of applications maintain a `UserTokenCache` and can acquire a token silently (in cases where the token is already in the token cache). This operation also refreshes the tokens if needed. 
- Both manage user accounts (get the accounts from the user token cache (`GetAccountsAsync`), get an account from its identifier (`GetAccountAsync`), to remove an account (`RemoveAccountAsync`)).
- Public client applications have four ways of acquiring a token (four flows), whereas confidential client applications have three (+ one method to compute the URL of the identity provider authorize endpoint). For more details see [Scenarios](Scenarios) and [Acquiring tokens](Acquiring-Tokens)

> If you have used ADAL in the past, you might have noticed that, contrary to ADAL.NET's Authentication context, the ``clientID`` (also named *applicationID* or *appId*) is passed once at the construction of the Application, and no longer needs to be repeated when acquiring a token. This is the case both for a public and a confidential client application. Constructors of confidential client applications are also passed client credentials: the secret they share with the identity provider

## Instantiating an Application

### Pre-requisites

Before instantiating your app you'll need to have [registered](Register-your-application-with-Azure-Active-Directory) it. You will therefore know:
- it's `clientID` (a string representing a GUID)
- the identity provider  URL (named the instance) and the sign-in audience for your application. These two parameters are collectively known as the authority.
- possibly the `TenantID` in the case you are writing a line of business application (just for your organization, also named single-tenant application)
- in case it's a confidential client app, it's application secret (`clientSecret` string) or certificate (of type `X509Certificate2`)
- for web apps, and sometimes for public client apps (in particular when your apps needs to use a broker), you'll have also set the `redirectUri` where the identity provider will contact  back your application with the security tokens.

### Using the builders to instantiate an app

With MSAL.NET 3.x, the recommended way to instantiate an application is by using the application builders: `PublicClientApplicationBuilder` and `ConfidentialClientApplicationBuilder`. They offer a powerful mechanism to configure the application either from the code, or from a configuration file, or even by mixing both approaches.

> You can still, in MSAL 3.0, use the constructors for PublicClientApplication. We've left them to avoid breaking your applications between MSAL 2.x and MSAL 3.x, but we'd like to deprecate them in the future (based on your feedback)

#### Instantiating a public client application from code

The following code instantiates a Public client application signing users in the Microsoft Azure public cloud, with their work and school accounts, or their personal Microsoft accounts.

```CSharp
IPublicClientApplication app = PublicClientApplicationBuilder.Create(clientId)
    .Build();
```

#### Instantiating a confidential client application from code

In the same way, the following code instantiates a confidential application (a Web app located at `https://myapp.azurewebsites.net`) handling tokens from users in the Microsoft Azure public cloud, with their work and school accounts, or their personal Microsoft accounts. The application is identified with the identity provider by sharing a client secret:

```CSharp
string redirectUri = "https://myapp.azurewebsites.net";
IConfidentialClientApplication app = ConfidentialClientApplicationBuilder.Create(clientId)
    .WithClientSecret(clientSecret)
    .WithRedirectUri(redirectUri )
    .Build();
```

As you might know, in production, rather than using a client secret, you might want to share with Azure AD a certificate. The code would then be the following:

```CSharp
IConfidentialClientApplication app = ConfidentialClientApplicationBuilder.Create(clientId)
    .WithCertificate(certificate)
    .WithRedirectUri(redirectUri )
    .Build();
```

#### Instantiating a public client application from configuration options

The following code instantiates a Public client application from a configuration object, which could be filled-in programmatically or read from a configuration file

```CSharp
PublicClientApplicationOptions = GetOptions(); // your own method
IPublicClientApplication app = PublicClientApplicationBuilder.CreateWithApplicationOptions(options)
    .Build();
```

#### Instantiating a confidential client application from a configuration options

The same kind of pattern applies to confidential client applications. You can also add other parameters using .WithXXX modifiers (here a certificate).

```CSharp
ConfidentialClientApplicationOptions = GetOptions(); // your own method
IConfidentialClientApplication app = ConfidentialClientApplicationBuilder.CreateWithApplicationOptions(options)
    .WithCertificate(certificate)
    .Build();
```

#### Possible options

The following class diagram details the application options. These options can all be present in a configuration file.

![image](https://user-images.githubusercontent.com/13203188/53413024-3c0add00-39cb-11e9-86a9-acd54e77157a.png)

The application options can be grouped into:
- registration options, including:
  - Authority (identity provider and sign-in audience for the application), possibly the tenant ID
  - redirect URI
  - client secret for a confidential client application
- logging options (log level, control of the PII, name of the component using the library)

##### Authority

The Authority can be:
- an Azure Active directory Cloud authority
- an Azure AD B2C authority. See [B2C specifics](https://aka.ms/msal-net-b2c)
- an ADFS authority (coming soon. See [ADFS support](https://aka.ms/msal-net-adfs-support)

Azure Active directory Cloud authorities have two parts:
- the identity provider **instance**
- the sign-in **audience** for the application
Both can be concatenated and provided as the authority URL. In versions of MSAL.NET prior to MSAL 3.x, you had to compose the authority yourself depending on the cloud you wanted to target, and the sign-in audience.

The **instance** is used to specify if your application is signing users from the Microsoft Azure public cloud, or from national or sovereign clouds. It can be specified
- either  using the `AzureCloudInstance` enumeration. This is the simplest

   <img src="https://user-images.githubusercontent.com/13203188/53413002-31504800-39cb-11e9-9d38-4240c770f6ea.png" width="30%"/>
- or by passing the URL to the |sovereign cloud instance](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-national-cloud#azure-ad-authentication-endpoints) as the Ìnstance` member, if you know it.

If both `Instance` and `AzureCloudInstance` are specified, MSAL.NET will throw an explicit exception

If you don't specify an instance your app will target the AzureCloudInstance.AzurePublic, that is the instance of URL `https://login.onmicrosoftonline.com`

The sign-in audience depends on the business for your application:
- if you are a line of business (LOB) developer, you'll probably will produce a single tenant application, which will be used only in your organization. In that case you  need to specify what this organization is, either by its tenant ID (ID of your Azure active directory), or a domain name associated with this Azure Active Directory
- if you are an ISV, you might want to sign-in users with their work and school accounts in any organizations, or some organizations (multi-tenant app), but you might also want to have users sign-in with their Microsoft personal account.

You'll specify the audience by using:
- either the `AadAuthorityAudience` enumeration. Again, this is the simplest.

  <img src="https://user-images.githubusercontent.com/13203188/53413007-344b3880-39cb-11e9-8c5e-8c464544fc43.png" width="30%"/>

- or the `TenantId`, which can be:
  - a GUID, (that's the ID of your azure active directory), for single tenant applications
  - a domain name associated with your azure active directory (still in the case of single tenant application)

- You can still use, as a `TenantId` one of the placeholders in place of the `AadAuthorityAudience` enumeration:
    - `organizations` for a multi tenant application
    - `consumers` to sign-in users only with their personal accounts
    - `common` to sign-in users with their work and school account or Microsoft personal account

If you specify both `AadAuthorityAudience` and `TenantId`, MSAL.NET will throw a meaningful exception

If you don't specify an audience your app will target the AadAuthorityAudience.AzureAdAndPersonalMicrosoftAccount (that is `common`).

Note that the effective audience for your application will be the minimum (if there is an intersecton) of the audience you set in your application and the audience specified in the application registration. Indeed, the application registration experience ([App Registration Preview](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredAppsPreview)) lets you specify the audience (Supported account types) for the application. See [Quickstart: Register an application with the Microsoft identity platform (Preview)](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app) for more details about it.

                    | App registration ->  | MyOrg             | MultipleOrgs      | AzureAdAndPersonalMicrosoftAccount 
-------------       | ----------------- | ----------------- | ----------------- |
AzureAdMyOrg        | AzureAdMyOrg      | AzureAdMyOrg
AzureAdMultipleOrgs | AzureAdMultipleOrgs | AzureAdMyOrg 
AzureAdAndPersonalMicrosoftAccount | AzureAdAndPersonalMicrosoftAccount | 

##### Logging

The other options enable logging and troubleshooting. See the [Logging](Logging) page

##### Reference

See the reference documentation for [ApplicationOptions]() and [ConfidentialClientApplicationOptions]() for more details about each property of these classes

### Builder options

You've seen, on the code snippets using builders, that we have applying a number of .With methods (`.WithCertificate`, `.WithRedirectUri`). The following picture shows all the With methods that can be applied on application builders:

![image](https://user-images.githubusercontent.com/13203188/53405198-98fc9800-39b7-11e9-80fb-802361fc1707.png)

#### Authority

##### Default authority
If you don't specify the authority in the construction of the application, the default value for authority is the value of the ``DefaultAuthority`` static member that is "https://login.microsoftonline.com/common/". This means your applications multi-tenant by default.

##### Tenanted authority

It's always possible for the application developer to target a specific tenant for a line of business application by using $"https://login.microsoftonline.com/{tenant}/" where `tenant` is either the tenant ID for the Azure Active Directory, or a domain associated with the azure active directory

##### Other well known authorities

It's also possible to target a more specific category of users (such as only business or only personal accounts). For this, the authority will need to be
- https://login.microsoftonline.com/organizations/ for businesses (read Azure AD accounts). Interestingly using /organizations in MSAL targets the same accounts than using /common with ADAL (as the Azure AD v1.0 endpoint is only about Azure AD accounts)
- https://login.microsoftonline.com/consumers/ for personal accounts (read MSA)
- Finally, to apply an Azure AD B2C policy, you can use $"https://login.microsoftonline.com/tfp/{tenant}/{policyName}" where `tenant` is the name of the Azure AD B2C tenant, and policy name the name of the policy (for instance "b2c_1_susi" for sign-in/sing-up)

##### Authority validation

You have the possibility of bypassing the authority validation by setting the ``ValidateAuthority`` property of the application to ``false``. Note that the validation is not done in the constructor, but the first time an interaction with the STS is required (for instance the first time the developer tries to acquire a token).
You will have to do it for Azure AD B2C tenant for the moment.

#### Redirect URI

For public client applications developers using MSAL.NET:
- don't need to pass the ``RedirectUri`` as its automatically computed by MSAL.NET. This RedirectUri is set to the following values depending on the platform:

- ``urn:ietf:wg:oauth:2.0:oob`` for all the Windows platforms
- ``msal{ClientId}://auth`` for Xamarin Android and iOS

However, the redirect URI needs to be configured in the [App Registration Preview](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredAppsPreview)

![image](https://user-images.githubusercontent.com/13203188/48255596-801ea580-e40d-11e8-8c26-cf167388d5c4.png)

it is possible to override the Redirect Uri using the ``PublicClientApplication`` ``RedirectUri`` property for instance:

- ``RedirectUriOnAndroid`` = "msauth-5a434691-ccb2-4fd1-b97b-b64bcfbc03fc://com.microsoft.identity.client.sample";
- ``RedirectUriOnIos`` = "adaliosxformsapp://com.yourcompany.xformsapp";

If you do, you'll also need to add your custom RedirectUri to the application registration

#### UseCorporateNetwork

Finally, MSAL ``PublicClientApplication`` for WinRT have another boolean property named ``UseCorporateNetwork``. Its behavior is explained in detail in [Properties of PlatformParameter specific to WinRT and UWP](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/uwp-specificities#properties-of-platformparameter-specific-to-winrt-and-uwp-corporate-network).


###  ConfidentialClientApplication

![image](https://user-images.githubusercontent.com/13203188/44658812-5eaf3f80-aa02-11e8-9f4a-0f815d4af947.png)

In addition to the ``ClientId``, confidential client application constructors also take:
- A redirect URI (or Reply URI), which is the URI at which Azure AD will contact back the application with the token. This can be the URL of the Web application / Web API if the confidential is one of these. 
**Tip:** This redirect URI needs to be registered in the app registration. This is especially important when you deploy an application that you have initially tested locally; you then need to add the reply URL of the deployed application in the application registration portal.
- client credentials of type ClientCredential which represent the application identity (a secret string, or a certificate which public key was shared with Azure AD part of the application registration)

![image](https://user-images.githubusercontent.com/13203188/37058029-1dff9ffc-2181-11e8-936a-490952144aea.png)

Optionally, the application developer can also provide
- the authority, if he does not want to target the Azure AD common endpoint (which is ``DefaultAuthority``)
- two caches of type TokenCache:
  - the user token cache (for the on-behalf-of grant). This is the same cache as in the case of public client applications.
  - the application cache, which is only used for the client credential flow where the application acquires tokens in its own name, that is for no user (``AcquireTokenForClientAsync``)

> Important: don't use the same cache instance for both arguments!


## Sample code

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

Now, to create your application, you will just need to write the following code:

```CSharp
SampleConfiguration config = SampleConfiguration.ReadFromJsonFile("appsettings.json");
var app = PublicClientApplicationBuilder.CreateWithApplicationOptions(config.PublicClientApplicationOptions)
           .Build();
```

and of course, you understand that before the .Build(), you can override your configuration with calls to .WithXXX as seen previously.