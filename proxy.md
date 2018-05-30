# Using MSAL.NET with a proxy

If you use an application leveraging MSAL.NET and this application sits behind a proxy, you might wonder how to set the values for this proxy

## Case of .NET Framework

MSAL.NET does not propose any API to set a proxy, however you can use the system level API: the HttpClients used by MSAL.NET are able to use it.

```CSharp
#using using System.Net;
...
{
 // Set the proxy
 IWebProxy proxy = new WebProxy("http://proxyserver:80", true);
 WebRequest.DefaultWebProxy = proxy;

 // Use MSAL.NET
}
```

## Case of .NET Core

Setting the DefaultWebProxy does not work yet in .NET Core thought yet. Workarounds for using a proxy with .NET Core are discussed in [Running on dotnet core does not respect WebRequest.DefaultWebProxy](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/566)