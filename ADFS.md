**ADFS 2019 is now supported in MSAL.NET 3.1**

##  Active Directory Federation Services (ADFS)

Active Directory Federation Services (ADFS) allows developers to handle federated identity and access management with existing Active Directory deployments. You are able to grant access to applications hosted outside of your active directory intranet to users within. This can be achieved using many of the same authentication scenarios that AAD users are authenticated with.

Below is a list of some of the APIs MSAL provides to enable authentication for ADFS scenarios:

### Interactive authentication
``AcquireTokenInteractive(IEnumerable<string> scopes)``

### Silent authentication
``AcquireTokenSilent(IEnumerable<string> scopes, IAccount account)``

### Client credential authentication
``AcquireTokenForClient(IEnumerable<string> scopes)``

### User name and password authentication
``AcquireTokenByUsernamePassword(IEnumerable<string> scopes, string username, SecureString password)``

### On behalf of user authentication
``AcquireTokenOnBehalfOf(IEnumerable<string> scopes, UserAssertion userAssertion)``

### Device Code Flow
Currently not supported. Will supported in future releases.

While these apis are normally used for AAD users, if an ADFS user name is entered into the user name field on the sign in page, that user will be redirected to their respective ADFS instance in which their account is registered. 

## ADFS Direct scenarios
While it is perfectly fine to let ADFS users sign in to the common Azure AD endpoint (https://login.microsoftonline.com/common/) since they will be redirected to the correct sign in page, there are instances where it would be preferable to connect directly to the ADFS authenticaiton endpoint instead. This can be achieved by using the following api:

```CSharp
/// <summary>
/// Adds a known Authority corresponding to an ADFS server. See https://aka.ms/msal-net-adfs
/// </summary>
/// <param name="authorityUri">Authority URL for an ADFS server</param>
/// <param name="validateAuthority">Whether the authority should be validated against the server metadata.</param>
/// <remarks>MSAL.NET will only support ADFS 2019 or later.</remarks>
/// <returns>The builder to chain the .With methods</returns>
     public T WithAdfsAuthority(string authorityUri, bool validateAuthority = true)
```
Here is an example:
```CSharp
IPublicClientApplication pca = PublicClientApplicationBuilder
			      .Create("Client ID")
                              .WithRedirectUri("https://ClientRedirectUri")
                              .WithAdfsAuthority("https://ADFS_Authority")
                              .Build();
```

**NOTE:** When connecting directly to an ADFS endpoint, once the sign in process is complete, the id token that is returned will have slightly different claims compared to a token that was acquired through the common endpoint. For example, an id token from the common endpoint will have a ``preferred_username`` claim with the user's "user name". However, an id token acquired directly from the ADFS server will have a ``upn`` claim with the user name of the user.

For more information on ADFS please visit [AD FS Overview](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/ad-fs-overview).