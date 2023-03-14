
# Managed Identity
A common challenge for developers is the management of secrets, credentials, certificates, and keys used to secure communication between services. Managed identities eliminate the need for developers to manage these credentials. For more information on managed identity see: https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview

# How to use managed identity in MSAL

There are two types of managed identities. You can learn more about managed identity types [here](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview#managed-identity-types)

MSAL supports acquiring tokens for both managed identity types.

## System assigned managed identity
```
IManagedIdentityApplication mi = ManagedIdentityApplicationBuilder.Create()
                .WithExperimentalFeatures()
                .Build();

AuthenticationResult result = await mi.AcquireTokenManagedIdentity(resource) // resource to acquire token for. For example https://management.azure.com
    .ExecuteAsync()
    .ConfigureAwait(false);
```

## User assigned managed identity
```
IManagedIdentityApplication mi = ManagedIdentityApplicationBuilder.Create(userAssignedId) // userAssignedId can be client id or resource id (if client id is not generated) for the user assigned managed identity
                .WithExperimentalFeatures()
                .Build();

AuthenticationResult result = await mi.AcquireTokenManagedIdentity(resource) // resource to acquire token for. For example https://management.azure.com
    .ExecuteAsync()
    .ConfigureAwait(false);
```

> For MSAL logging see: https://aka.ms/msal-net-logging

> By default MSAL supports in-memory caching. To explore MSAL's caching options to provide custom cache see https://aka.ms/msal-net-token-cache-serialization. Currently, we would recommend to not share a cache between 2 azure sources with system assigned managed identity enabled. This is a known issue where same token will be shared for both the sources.

# Managed Identity Sources Supported by MSAL
MSAL supports the following sources for managed identity. [Here](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/managed-identities-status) is the list of Azure services that can use managed identities to access other services

Supported: 
* Azure App Services (api-version : 2019-08-01)
* IMDS (VMs)
* Azure Arc
* Cloud Shell
* Service Fabric

# Troubleshooting
For failed requests, the error response contains a correlation id that can be used for further investigation. The MSAL's correlation id generated in MSAL or passed in to MSAL is different than the one returned in server error response as MSAL cannot pass the correlation id to managed identity token acquisition endpoints.

### MsalServiceException Error Code: managed_identity_failed_response Error Message: An unexpected error occurred while fetching the AAD token
This exception might mean that the resource you are trying to acquire token for is either not supported or is in wrong format. Some examples of expected resource is `https://management.azure.com/.default`, `https://management.azure.com`, `https://graph.microsoft.com`

### System.Net.Http.HttpRequestException: A socket operation was attempted to an unreachable network.
This exception might mean that you are using a resource where MSAL does not support acquiring token for managed identity or you are running the sample code from a dev machine where the endpoint to acquire token for managed identity are unreachable.

