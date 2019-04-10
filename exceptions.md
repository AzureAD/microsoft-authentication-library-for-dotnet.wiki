> This page is for MSAL 3.x
> 
> If you are interested in MSAL 2.x, please see [exceptions 2.x](exceptions-2.x)

### Exceptions in MSAL.NET

Exceptions in MSAL.NET are intended for app developers to troubleshoot and not for displaying to end-users. Exception messages are not localized. 

When showing exceptions to the user, you can use the exception type and the ErrorCode to distinguish between exceptions. You will find most error codes are constants of CoreErrorMessages or MsalErrorMessage. Click [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/reference-aadsts-error-codes) for a list of known service exceptions.

#### MsalUiRequiredException

The "Ui Required" is proposed as a specialization of ``MsalServiceException`` named ``MsalUiRequiredException``. This means you have attempted to use a non-interactive method of acquiring a token (e.g. AcquireTokenSilent), but MSAL could not do it silently. 

### Exception types
### IMAGE NEEDS TO BE UPDATED HERE-----------------------------------------------------------------------------------
![image](https://user-images.githubusercontent.com/13203188/37082863-968a8892-21e5-11e8-981a-2b1000f45da4.png)

### Handling Claim challenge exceptions in MSAL.NET

In some cases, when the Azure AD tenant admin has enabled conditional access policies, your application will need to handle claim challenge exceptions. This will appear as an `MsalServiceException` which `Claims` property won't be empty. For instance if the conditional access policy is to have a managed device (Intune) the error will be something like `AADSTS53000: Your device is required to be managed to access this resource` or something similar.

To handle the claim challenge, you will need you need to use the WithExtraQueryParameters method on the PublicClientApplicationBuilder class as shown below:
- Let's assume here that The claims are already surfaced in the `MsalServiceException. 
- The PublicClientApplicationBuilder will allow you to add extra query parameters using the WithExtraQueryParameters method like this
```CSharp
Dictionary<string, string> extraQueryParameters = new Dictionary<string, string>();
extraQueryParameters.Add("claims", msalServiceException.Claims)
IPublicClientApplication pca = PublicClientApplicationBuilder.WithExtraQueryParameters(extraQueryParameters)
```

 

