## Region auto-discovery failure

### Symptom 

You hit the global ESTS endpoint instead of a regional endpoint. 

### Possible causes

a. The Azure system you deployed to does not support region discovery  (e.g. IMDS service is not available, or REGION_NAME variable is not set by Azure team)
b. IMDS call times out or fails. Currently it is set to wait for 2 seconds for a response.

### How to debug the issue

Auto-discovery happens once and only once. The outcome is stored in memory and auto-discovery is not attempted again, for performance reasons. So to understand why auto-discovery fails, you need to capture the logs when the process starts. 

1. To understand what endpoint you hit, monitor `AuthenticationResult.AuthenticationResultMetadata.TokenEndpoint`. Regionalized endpoints are in the format `<region>.login.microsoft.com/<tenant>/oauth2/v2.0/token`

2. Add verbose logging to MSAL

Logging details [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/logging#add-a-log-callback ). Note that you should not run with Verbose logging for a long time, as it impacts perf.

3. Restart the service 

Restart your service and capture logs. Look at `AuthenticationResult.AuthenticationResultMetadata.TokenEndpoint` to understand if auto-discovery failed. Send the logs to the MSAL team. 

Note: https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/2975 will improve troubleshooting.


## AcquireTokenInteractive crashes on UWP app for ARM64

### Symptom
On ARM64 (for example a Surface Pro X) , if the app crashes with an unrecoverable exception in SharedLibrary.dll

### Workaround

add this to the csproj:
```Xml
<UseDotNetNativeSharedAssemblyFrameworkPackage>false</UseDotNetNativeSharedAssemblyFrameworkPackage>
```

## GetAccountAsync doesn't return any account in clouds scenarios

### Symptom

- You are building an application which acquires tokens for a sovereign clouds, using AcquireTokenXXX().WithAuthority().. 
- When you try to get an account for a given account ID, the method GetAccountAsync of the application returns null.

### Solution

When building your application, even if you don't know the tenant yet, be sure to use an authority of the same cloud as the one for which you'll acquire tokens.

### Explanation
When you create your ConfidentialClientApplicaiton object, if you do not specify the authority, it defaults to https://login.microsoftonline.com/common. You then override this at the request level. This works fine for getting tokens.
The problem is that when you call app.GetAccountsAsync(), MSAL needs to filter by the environment (public cloud, Fairfax etc.) but it doesn’t have this information, so it uses the default (public cloud). Hence GetAccountsAsync() returns 0 accounts, because all your accounts are Fairfax.

To solve this, just add WithAuthority to the ConfidentialClientApplicationBuilder, even if you don’t know the tenant (e.g. use “common”), since you override it anyway at the request level. But the app object must be tied to the right cloud.
