> This page is for MSAL 3.x
> 
> If you are interested in MSAL 2.x, please see [exceptions 2.x](exceptions-2.x)

## Exceptions in MSAL.NET

Exceptions in MSAL.NET are intended for app developers to troubleshoot and not for displaying to end-users. Exception messages are not localized. 

### Exception types

<img alt="MSAL.NET Exception" src="https://user-images.githubusercontent.com/13203188/55964057-4976e080-5c74-11e9-8880-b8f631e38da0.png" width="70%"/>

When processing exceptions, you can use the exception type itself and the `ErrorCode` member to distinguish between exceptions. The values of `ErrorCode` are constants of [MsalError](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.msalerror?view=azure-dotnet#fields)

You can also have a look at the fields of [MsalClientException](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.msalexception?view=azure-dotnet#fields), [MsalServiceException](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.msalserviceexception?view=azure-dotnet#fields), [MsalUIRequiredException](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.msaluirequiredexception?view=azure-dotnet#fields)

In the case of `MsalServiceException`, the error code might contain a code which you can find in [Authentication and authorization error codes](https://docs.microsoft.com/en-us/azure/active-directory/develop/reference-aadsts-error-codes)

#### MsalUiRequiredException

The "Ui Required" is proposed as a specialization of ``MsalServiceException`` named ``MsalUiRequiredException``. This means you have attempted to use a non-interactive method of acquiring a token (e.g. AcquireTokenSilent), but MSAL could not do it silently. this can be because:
- you need to sign-in
- you need to consent
- you need to go through a multi-factor authentication experience.


The remediation is to call `AcquireTokenInteractive`

```CSharp
try
{ 
 app.AcquireTokenXXX(scopes, account)
   .WithYYYY(...)
   .ExecuteAsync()
}
catch(MsalUiRequiredException ex)
{
 app.AcquireTokenInteractive(scopes)
    .WithAccount(account)
    .WithClaims(ex.Claims)
    .ExcecuteAsync();
}

```

### Handling Claim challenge exceptions in MSAL.NET

In some cases, when the Azure AD tenant admin has enabled conditional access policies, your application will need to handle claim challenge exceptions. This will appear as an `MsalServiceException` which `Claims` property won't be empty. For instance if the conditional access policy is to have a managed device (Intune) the error will be something like `AADSTS53000: Your device is required to be managed to access this resource` or something similar.

To handle the claim challenge, you will need to use the .WithClaim() method of PublicClientApplicationBuilder class as shown above:

### Retry policy

Developers are expected to implement their own retry policies when calling MSAL. MSAL makes HTTP calls to the AAD service, and occasional failures can occur, for example the network can go down or the server is overloaded.  


### Simple retry for errors with HTTP error codes 500-600

See also [Simple retry for errors with HTTP error codes 500-600](retry-after#simple-retry-for-errors-with-http-error-codes-500-600) and [Http 429 (Retry After)](retry-after#http-429-retry-after)

### Error Codes

<img alt="MSAL.NET Exception" src="https://user-images.githubusercontent.com/13203188/55964069-4e3b9480-5c74-11e9-8d8c-cbd9ec08603b.png" width="60%"/>
