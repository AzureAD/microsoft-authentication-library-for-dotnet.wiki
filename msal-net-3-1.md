# MSAL.NET 3.1 released

We are excited to announce that 3 weeks after MSAL.NET GA-ed, we are releasing a first incremental update bringing features you've been asking for:

- ADFS 2019 support
- Asynchronous token cache serialization
- Interactive token acquisition on .NET Core (through the OS browser), including on Linux and Mac

## ADFS 2019

You can now connect directly to ADFS 2019. For this, you'll use the existing Builder method:

For more details see []()

## Asynchronous token cache serialization

Until MSAL.NET 3.1, when you wanted to customize token cache serialization, you had to provide synchronous methods. This means that the whole process was blocked when storage was happening, which could be damageable for performance, for instance of Web Apps or Web APIs using a SQL token cache.

The `ITokenCache` interface now contains three new methods to set asynchronous callbacks: `SetAfterAccessAsync`, `SetBeforeAccessAsync`, `SetBeforeWriteAsync`

```CSharp
public interface ITokenCache 
{
 ...       
 void SetAfterAccessAsync(Func<TokenCacheNotificationArgs, Task> afterAccess);
 void SetBeforeAccessAsync(Func<TokenCacheNotificationArgs, Task> beforeAccess);
 void SetBeforeWriteAsync(Func<TokenCacheNotificationArgs, Task> beforeWrite);
 ...
}
```
