# MSAL.NET 3.0.0 released

## Breaking changes

**Work in Progress**

### Some properties on Applications now need to be set by builders, and read through the configuration

Until MSAL.NET 3.0, you could set and read a number of properties on the application. From MSAL.NET 3.x
you now need to:
- set this properties when you are building the application
- read them from the application's configuration

Here is the detail

**IClientApplicationBase** and **ClientApplicationBase**

| Property | Description | Which method of the application builder to user | How to read it?
 --------- | ---------   | ---------   | ---------  
 Component | Identifier of the component (libraries/SDK) consuming MSAL.NET, allowing for disambiguation between MSAL usage by the app vs MSAL usage by component libraries (mostly for telemetry purpose) | `.WithComponent(component)` | `app.AppConfig.Component`
SliceParameters | Used to be a set of custom query parameters that may be sent to the STS for dogfood testing or debugging as a string of segments of the form <c>key=value</c> separated by an ampersand character | `.WithExtraQueryParameters` |
ValidateAuthority | No longer needed | .WithAADAuthority does not require it, .WithB2CAuthority either, .WithAuthority has a Boolean for specific cases | 
RedirectUri  | The redirect URI (also known as Reply URI or Reply URL), is the URI at which Azure AD will contact back the application with the tokens | Set to defaults, or, for client applications, in the constructor. | .WithRedirectUri | app.AppConfig.RedirectUri

### MSAL.NET 3.x no longer uses SecureString

The recommendation of the .NET team is to avoid using secure strings. They are not that secure (not implemented at the OS level) and are difficult to use in managed code. If you are interested in details, look at this article: [
DE0001: SecureString shouldn't be used](https://github.com/dotnet/platform-compat/blob/master/docs/DE0001.md)

Therefore we are changing the signature of `AcquireTokenByUsernamePasswordAsync` so that the password is now a plain string.

```CSharp
AcquireTokenByUsernamePasswordAsync(IEnumerable<string> scopes,
                                    string username,
                                    string password)
```

### UIBehavior renamed to Prompt and UIBehavior.Never obsoleted

The UIBehavior was used until MSAL.NET 3.x to specify, in AcquireTokenAsync (interactive) which prompt the application developer wanted to expose to the user. The class was renamed to `Prompt`.

`UIBehavior.Never` was also removed as the recommended pattern is to use AcquireTokenSilent and then, if you get an MsalUiRequiredException, call AcquireTokenAsync (MSAL 2.x API) or AcquireTokenInteractive() from MSAL 3.x