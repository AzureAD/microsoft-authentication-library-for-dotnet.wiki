For client credential (app 2 app) flow, please see https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Client-credential-flows which has a topic on High-Availablity first.

# Use the latest MSAL 

MSAL is used by many applications, both Microsoft internal and external. We treat scalability issues as high priority bugs. Using the latest version of the library ensures it has the latest scalability improvements.

You also want to check if you should use Microsoft Identity Web, a higher level library for web apps and web APIs, which does a lot of what is described below for your. See [Is MSAL right for me?](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Is-MSAL.NET-right-for-me%3F), which proposes a decision tree to choose the best solution depending on your platform and contraints.

# Use the token cache 

> Note: if you use Microsoft.Identity.Web, you don't need to worry about the cache, as it implements the right cache behavior. If you don't use Microsoft.Identity.Web but are building a web app or web API, you'd want to consider an [hybrid approach](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Is-MSAL.NET-right-for-me%3F#use-hybrid-model-msalnet-and-microsoft-identity-web)

**Default behaviour:** MSAL builds an internal in-memory cache of tokens when it fetches tokens from AAD.

**Recommendation:** Make sure you call `AcquireTokenSilent` method which first checks the cache for a valid token before making a call to AAD. 

**Default behaviour:** Each `PublicClientApplication` (PCA) or `ConfidentialClientApplication` (CCA) maintains a token cache in memory.

**Recommendation:** Do not re-create a new application object for each token request, unless cache serialization is enabled (see next point), because once the application instance is garbage collected, the internal cache will be disposed of too.

**Default behaviour:** Using a singleton `ConfidentialClientApplication` tends to lead to slower performance, as each request has to search through many cache items. This does not apply to `AcquireTokenForClient` / app cache.

**Recommendation:** See [token caching](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/token-cache-serialization#token-cache-for-a-web-app-or-web-api-confidential-client-application)

**Default behaviour:** MSAL maintains a secondary ADAL token cache for migration scenarios between ADAL and MSAL. ADAL cache operations are very slow.
**Recommendation:** Disable ADAL cache if you are not interested in migrating from ADAL. This will make a **BIG** perf improvement - see perf measurements [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/pull/2309). 

Add `WithLegacyCacheCompatibility(false)` when constructing your app to disable ADAL caching.

# Serialize your token cache

> Note: if you use Microsoft.Identity.Web, you don't need to worry about the cache, as it implements the right cache behavior. If you don't use Microsoft.Identity.Web but are building a web app or web API, you'd want to consider an [hybrid approach](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Is-MSAL.NET-right-for-me%3F#use-hybrid-model-msalnet-and-microsoft-identity-web)

**Default behaviour:** MSAL caches the tokens in memory. Each `ConfidentialClientApplication` instance has its own internal token cache. In-memory cache can be lost, for example, if the object instance is disposed or the whole application is stopped. 

**Recommendation:** Use the cache read and write callbacks, exposed by MSAL, to persist the internal cache. Customers have reported good results when using Redis and other distributed cache stores. Details [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/token-cache-serialization).

# Retry Policy

**Default behaviour**: MSAL will retry failed 5xx requests once, then block similar requests for 1 minute.

**Recommendation**: 

- Add your own retry logic around `AcquireToken*` methods, using a library like Poly. 
- ESTS may reply with a 429 Too Many Requests that contains a Retry-After header. Make sure to obey this value, otherwise you will get throttled.  [More details about Retry-After](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/retry-after)

# One Confidential Client per session

In web app and web API scenarios, it is recommended to use a new `ConfidentialClientApplication` on each session and to serialize in the same way - one token cache per session. This scales well and also increases security. The [official samples](https://docs.microsoft.com/en-gb/azure/active-directory/develop/sample-v2-code) show how to do this.

> Note: Microsoft.Identity.Web does this.

# HttpClient 

**Default behaviour**: An HttpClient is created for each `PublicClientApplication` / `ConfidentialClientApplication`. This does not scale well for web sites / web API where we recommend to have a `ClientApplication` object for each user session.

**Recommendation**: Provide your own scalable HttpClientFactory. On .NET Core we recommend that you inject the [System.Net.Http.IHttpClientFactory](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-3.0). This is described in more detail [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/HttpClient).

# Pro-Active Token renewal

### Goal

Increase application availability by issuing longer lived access tokens and implementing a pro-active renewal strategy.

## Status quo 
By default, AAD issues access tokens with a 1h expiration. MSAL considers the token as expired 5 min before and will request a new token from AAD. This is a silent operation. If an AAD outage occurs when a refresh is needed, MSAL will fail. The failure propagates to the calling application and impacts availability.

## Pro-active token renewal
To overcome this MSAL tries to ensure than an app always has fresh tokens. AAD outages rarely take more than a few hours, so if MSAL can guarantee that a token always has at least a few hours of availability left, the application will not be impacted by the AAD outage. 

### Conditions for use
- Use MSAL.NET 
- [Configure](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-configurable-token-lifetimes) a token lifetime of more than 1h 

Then observe the `refresh_in` field in the response from ESTS:

![image](https://user-images.githubusercontent.com/12273384/108714872-05acbd80-7512-11eb-855d-a42b6ff01b0c.png)

### Internal MSAL Algorithm

- ESTS issues `expires_in` and `refresh_in` along with a token response. These are in seconds. They are cached by MSAL.
- `AcquireTokenSilent`, `AcquireTokenForClient`, `AcquireTokenOnBehalfOf` looks in the token cache for a token
- If a token is found, it is not expired and should be refreshed, then MSAL will make a call to ESTS to get a new token. 
- If this call fails because ESTS is down (i.e. HTTP 5xx error), then MSAL will return the old token, which is still valid.
- Note that MSAL only refreshes the token when the app calls one of these `AcquireToken*` methods. It does not schedule background requests, as it would not be feasible for most application types.









