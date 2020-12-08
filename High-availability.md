# Use the latest MSAL 

MSAL is used by many applications, both Microsoft internal and external. We treat scalability issues as high priority bugs. Using the latest version of the library ensures it has the latest scalability improvements.

# Use the token cache 

**Default behaviour:** MSAL builds an in-memory cache of tokens when it fetches tokens from AAD

**Recommendation:** Use this token cache by making sure you call `AcquireTokenSilent`. For service-to-service calls, `AcquireTokenForClient` uses the token cache by default.

**Default behaviour:** Each `PublicClientApplication` or `ConfidentialClientApplication` maintain a token cache in memory

**Recommendation:** Don't re-create the application object each time or make all application objects use the same cache (see next point).

# Serialize your token cache

**Default behaviour:** MSAL stores the token cache in memory. One cache per ConfidentialClientApplication object.

**Recommendation:** Take control of the token cache - you decide where it is going to be stored. Customers have reported good results when using Redis and other distributed cache stores. Details [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/token-cache-serialization).

# Retry Policy

**Default behaviour**: MSAL will retry failed 5xx requests once, then block similar requests for 1 minute.

**Recommendation**: 

- Add your own retry logic around `AcquireToken*` methods, using a library like Poly. 
- ESTS may reply with a 429 Too Many Requests that contains a Retry-After header. Make sure to obey this value, otherwise you will get throttled.  [More details about Retry-After](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/retry-after)

# One Confidential Client per session

In Web App and Web API scenarios, it is recommended to use a new `ConfidentialClientApplication` on each session and to serialize in the same way - one token cache per session. This scales well and also increases security. The [official samples](https://docs.microsoft.com/en-gb/azure/active-directory/develop/sample-v2-code) show how to do this.

# HttpClient 

**Default behaviour**: An HttpClient is created for each `PublicClientApplication` / `ConfidentialClientApplication`. This does not scale well for web sites / web api where we recommend to have a `ClientApplication` object for each user session.

**Recommendation**: Provide your own scalable HttpClientFactory. On .NET Core we recommend that you inject the [System.Net.Http.IHttpClientFactory](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-3.0). This is described in more detail [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/HttpClient).

# Pro-Active Token renewal

MSAL.NET supports auto refreshing longer lived tokens for several of the Microsoft services which supports Continuous Access Evaluation (CAE). Thus before writing your own background refresh please ensure you validate if your scenario is already covered with built-in MSAL capabilities.

By default, access tokens expire after 1h, and if AAD is busy when the tokens expire, your application will become unavailable because you cannot acquire a new access token and the old one is expired. You can improve the availability of your application by regularly forcing a refresh. We recommend to force a refresh every 30 min, or half the lifetime of the AT when this is a custom lifetime. 

It is important NOT to force refresh every time. Doing so will cause your application to add significant load to AAD, and AAD will throttle you. Instead, do this on a background thread at regular intervals.

This is especially recommended in service to service calls (i.e. the [Client Credential](https://docs.microsoft.com/en-gb/azure/active-directory/develop/msal-authentication-flows#client-credentials) grant):

```csharp
// ***On a background thread, invoke this every 30 min*** 
// (or half the lifetime of the AT)

IConfidentialClientApplication cca = ... // get or create the app, making sure it is bound to the token cache

try
{
    await cca.AcquireTokenForClient(scopes)
             .WithForceRefresh(true) // Do NOT force refresh every time!!
             .ExecuteAsync(); 

    // a successful call to the above ensures you have 
    // a fresh AT that can be used for the next 30 min

}
catch (MsalServiceException e)
{
   // log the exception, but do not throw, 
   // in case AAD is busy, try again later   
}
```

For user flows, this can be done in a similar way by calling `AcquireTokenSilent` plus `WithForceRefresh` from a background thread.




