## Client credential flows in MSAL.NET

### Availability

MSAL is a multi-framework library. All Confidential Client flows, including the  one presented here, **are available on**:

- .NET Core
- .NET Desktop
- .NET Standard

They are not available on the mobile platforms, because the OAuth2 spec states that there should be a secure, dedicated connection between the application and the Identity Provider. This secure connection can be achieved on web app or web API back-ends by deploying a certificate. It's also possible to use secret string, but this alternative is not recommended for production. It cannot be achieved on mobile and other client applications that are distributed to users. As such, these flows **are not available on**:

- Xamarin.Android
- Xamarin.iOS
- UWP

### Methods

In MSAL client credentials are similar to what they are in ADAL.NET, except that the Client Credentials are passed as a parameter of both ``ConfidentialClientApplication`` constructors:

![image](https://user-images.githubusercontent.com/13203188/37081843-a3bf7886-21e2-11e8-8899-2b81f0bb48e3.png)

Then, once the confidential client application is constructed, acquiring the token is a question of calling overrides of ``AcquireTokenForClientAsync``, passing the scope, and forcing or not a refresh of the token.
Focusing back on the construction of a confidential client application, client credentials can be, like in ADAL.NET, either an application secret or a Client Assertion certificate.

![image](https://user-images.githubusercontent.com/13203188/37081859-b8589822-21e2-11e8-9e1b-d68768a128ff.png)

The ``ClientAssertionCertificate`` class passed as an argument to the ConfidentialClientApplication constructors is similar to the ADAL.NET one, however, in this case, the ClientAssertionCertificate is a Client Assertion like the application secret. Unsurprisingly, the ClientAssertionCertificate is instantiated passing a X509Certificate2 instance.

![image](https://user-images.githubusercontent.com/13203188/37081953-048b0464-21e3-11e8-820b-4d49f28c6f8d.png)

### It uses the application token cache

`AcquireTokenForClientAsync` uses the application token cache (not the user token cache). application token cache is the second token cache passed in the constructor of ConfidentialClientApplication.
You don't need to call AcquireTokenSilentAsync before calling `AcquireTokenForClientAsync` (it checks the application cache itself and updates it)

### Scopes to request

The scope to request for a client credential flow is the name of the resource followed by `/.default`. This notation tells Azure AD to use the application level permissions declared statically during the application registration.

```CSharp
ResourceId = "someAppIDURI";
var scopes = new [] {  ResourceId+"/.default"};

var result = app.AcquireTokenForClientAsync(scopes);
```

### The Reply URL passed in the constructor is not used

In the case where your confidential client application uses only client credentials flow, the reply URL passed in the constructor can be anything except null. It's not used. (In the future, null would be allowed: See issue [#426](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/426))

## Protocol

For details about the protocol, see [Azure Active Directory v2.0 and the OAuth 2.0 client credentials flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow)

## Samples illustrating acquiring tokens interactively with MSAL.NET

Sample | Platform | Description
------ | -------- | -----------
[active-directory-dotnetcore-daemon-v2](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-v2) | .NET Core 2.1 Console | ![topology](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-v2/blob/master/ReadmeFiles/topology.png) A simple .NET Core application that displays the users of a tenant querying the Microsoft Graph using the identity of the application, instead of on behalf of a user. ![topology](https://github.com/Azure-Samples/active-directory-dotnetcore-daemon-v2/blob/master/ReadmeFiles/topology-certificates.png ) There is also a variation of the sample with certificates
[active-directory-dotnet-daemon-v2](https://github.com/Azure-Samples/active-directory-dotnet-daemon-v2) | ASP.NET MVC | ![topology](https://github.com/Azure-Samples/active-directory-dotnet-daemon-v2/blob/master/ReadmeFiles/topology.png)A web application that sync's data from the Microsoft Graph using the identity of the application, instead of on behalf of a user.

> Vanity URL: [https://aka.ms/msal-net-client-credentials](https://aka.ms/msal-net-client-credentials)