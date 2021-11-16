## Setting cache options

```csharp

var app = ConfidentialClientApplicationBuilder.Create(ClientId)
               .WithCertificate(cert)                                                               
               .Build();

app.AppTokenCache.SetCacheOptions(CacheOptions.EnableSharedCacheOptions);
app.UserTokenCache.SetCacheOptions(CacheOptions.EnableSharedCacheOptions);
```

## Cache options

`EnableSharedCacheOptions` - makes the cache static, so that it is shared between all instances of `ConfidentialClientApplication`