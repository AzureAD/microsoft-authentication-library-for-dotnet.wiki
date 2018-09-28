Note: this feature is not yet available in the public release of MSAL


## How to use it?

`PublicClientApplication`contains the method `AcquireTokenWithDeviceCodeAsync`

The following sample presents the most current case, with explanations of the kind of exceptions you can get, and their mitigations

```CSharp
static async Task GetATokenForGraph()
{
    string authority = "https://login.microsoftonline.com/contoso.com";
    string[] scopes = new string[] { "user.read" };
    PublicClientApplication app = new PublicClientApplication(clientId, authority);

    try
    {
        AuthenticationResult result = await app.AcquireTokenWithDeviceCodeAsync(scopes, deviceCodeCallback =>
            {
                Console.WriteLine(deviceCodeCallback.Message);
            },
            CancellationToken.None);

        Console.WriteLine(result.Account.Username);
    }
    catch (MsalServiceException ex)
    {
        // Kind of errors you could have (in ex.Message)

        // MsalServiceException: AADSTS90010: The grant type is not supported over the /common or /consumers endpoints. Please use the /organizations or tenant-specific endpoint.
        // you used common.
        // Mitigation: as explained in the message from Azure AD, the authoriy needs to be tenanted or otherwise organizations
    }
    catch (MsalClientException ex)
    {
        // Error Code: unknown_user Message: Could not identify logged in user
        // Explanation: You passed in an empty username and the library was unable to query the current Windows logged-in user or this user is not AD or AAD 
        // joined (work-place joined users are not supported). 

        // Mitigation 1: on UWP, check that the application has the following capabilities: Enterprise Authentication, 
        // Private Networks (Client and Server), User Account Information

        // Mitigation 2: Implement your own logic to fetch the username (e.g. john@contoso.com) and use the 
        // AcquireTokenByIntegratedWindowsAuthAsync overload that takes in the username
    }
    catch (OperationCanceledException ex)
    {
    }    
}
```
