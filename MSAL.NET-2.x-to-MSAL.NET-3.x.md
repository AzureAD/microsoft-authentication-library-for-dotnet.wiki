This page explains how to change the code to move from the MSAL 2.x to MSAL 3.x

```CSharp
IEnumerable<string> scopes;
IAccount account;
string authority;
bool forceRefresh;
```

## ClientApplicationBase

### AcquireTokenSilent

Used to acquire an access token from the user cache, and refresh it if needed

<table>
<tr><td>Instead of</td><td>use</td></tr>
<tr><td>

```CSharp
app.AcquireTokenSilentAsync(scopes,
                            account)
```
</td><td>

```CSharp
app.AcquireTokenSilent(scopes,
                       account)   
   .ExecuteAsync();
```
</td></tr>

<tr><td>

```CSharp
app.AcquireTokenSilentAsync(scopes,
                            account, 
                            authority,
                            forceRefresh)
```
</td><td>

```CSharp
app.AcquireTokenSilent(scopes, account)
   .WithAuthority(authority)
   .WithForceRefresh(forceRefresh)    
   .ExecuteAsync();
```
</td></tr>
</table>

## PublicClientApplication

### Constructors of PublicClientApplication

Instead of calling the constructor of PublicClientApplication directly, use the `PublicClientApplicationBuilder.Create()` or the `PublicClientApplicationBuilder.CreateWithOptions()` methods. The reference documentation page for [PublicClientApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.appconfig.publicclientapplicationbuilder?view=azure-dotnet-preview) shows all the options that you can use.

<table>
<tr><td>Instead of</td><td>use</td></tr>
<tr><td>

```CSharp
app=new PublicClientApplication(clientId);
```
</td><td>

```CSharp
app=PublicClientApplicationBuilder
    .Create(clientId)
    .Build();
```
</td></tr>

<tr><td>

```CSharp
app=new PublicClientApplication(clientId,
                                authority);
```
</td><td>

```CSharp
app=PublicClientApplicationBuilder
   .Create(clientId)
   .WithAuthority(authority)
   .Build();
```
</td></tr>
</table>