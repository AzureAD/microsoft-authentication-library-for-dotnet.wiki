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

