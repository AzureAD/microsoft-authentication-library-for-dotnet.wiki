# MSAL.NET 3.0.0 released

> This page is not complete yet. This is Work in Progress

## Changes in MSAL.NET 3.x

### Application configuration got simpler

> TODO

### Calling an AcquireToken method got simpler as well

> TODO

### Breaking changes in MSAL.NET 3.x

As seen above, we are proposing the new V3.0 API based on builders side by side with the previous V2.0 APIs (having AcquireTokenXXXAsync, and many overrides of these)

In order to leave you time to migrate to the new API, here is the plan that we propose:
- for the moment they are still both exposed, and we'd like to get your feedback on these.
- in 3 months, supposing that, like us, you love the new APIs, we'd want to deprecate the old V2.0 API. At that point if you still use them you'll see warnings encouraging you to move to the new API
- then in the next major version of MSAL.NET, the old V2.0 style APIs would disappear leaving a very simple shape for the
API: in the class diagram below, we've hidden the V2.0 style APIs, and therefore that give you an idea of what the public API could be in the next major release.

![image](https://user-images.githubusercontent.com/13203188/51684356-28471200-1fec-11e9-937a-009f02268aae.png)

However, as we were cleaning-up the public API, and simplifying it:
- Some properties of **IClientApplicationBase** and **ClientApplicationBase** did not make sense any longer
- we renamed a type (UIBehavior), and removed one of its constant (which usage was ambigious)

We introduced a small number of breaking changes which, we'd expect, should not affect you too much for most of the scenarios. 

#### Some properties on Applications now need to be set by builders, and read through the configuration

Some properties in the V2.0 API style were settable after the application construction. The V3 builder style makes the application properties immutable. From MSAL.NET 3.x, if you need to use these properties, you now need to:
- set them when you are building the application (that is with .With clauses on the application builder)
- read them from the application's configuration

Here is the detail. They all are held by 

| Property | Description | Which method of the application builder to user | How to read it?
 --------- | ---------   | ---------   | ---------  
 Component | Identifier of the component (libraries/SDK) consuming MSAL.NET, allowing for disambiguation between MSAL usage by the app vs MSAL usage by component libraries (mostly for telemetry purpose) | `.WithComponent(component)` | `app.AppConfig.Component`
SliceParameters | Used to be a set of custom query parameters that may be sent to the STS for dogfood testing or debugging as a string of segments of the form <c>key=value</c> separated by an ampersand character | `.WithExtraQueryParameters` |
ValidateAuthority | No longer needed | .WithAADAuthority does not require it, .WithB2CAuthority either, .WithAuthority has a Boolean for specific cases | 
RedirectUri  | The redirect URI (also known as Reply URI or Reply URL), is the URI at which Azure AD will contact back the application with the tokens | Set to defaults, or, for client applications, in the constructor. | .WithRedirectUri | app.AppConfig.RedirectUri

#### MSAL.NET 3.x no longer uses SecureString

The recommendation of the .NET team is to avoid using secure strings. They are not that secure (not implemented at the OS level) and are difficult to use in managed code. If you are interested in details, look at this article: [
DE0001: SecureString shouldn't be used](https://github.com/dotnet/platform-compat/blob/master/docs/DE0001.md)

Therefore we are changing the signature of `AcquireTokenByUsernamePasswordAsync` so that the password is now a plain string.

```CSharp
AcquireTokenByUsernamePasswordAsync(IEnumerable<string> scopes,
                                    string username,
                                    string password)
```

#### UIBehavior renamed to Prompt and UIBehavior.Never obsoleted

The UIBehavior was used until MSAL.NET 3.x to specify, in AcquireTokenAsync (interactive) which prompt the application developer wanted to expose to the user. The class was renamed to `Prompt`.

`UIBehavior.Never` was also removed as the recommended pattern is to use AcquireTokenSilent and then, if you get an MsalUiRequiredException, call AcquireTokenAsync (MSAL 2.x API) or AcquireTokenInteractive() from MSAL 3.x