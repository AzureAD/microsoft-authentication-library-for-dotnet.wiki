When using the default OS browser, MSAL needs to listen on on `http://localhost:port` and intercept the code that AAD sends when the user is done authenticating. 

To achieve this: 

1. During app registration, configure `http://localhost` as a redirect uri (not currently supported by B2C)
2. When you construct your PubliClientApplication, specify this redirect uri:

```csharp
IPublicClientApplication pca = PublicClientApplicationBuilder
                            .Create("<CLIENT_ID>")
                             // or use a known port if you wish "http://localhost:1234"
                            .WithRedirectUri("http://localhost")  
                            .Build();
```
If you configure `http://localhost`, internally MSAL will find a random open port and use it.


## Linux ## 

On Linux, MSAL will open the default OS browser using the xdg-open tool. To troubleshoot, try to open a page on your Linux box e.g. xdg-open "https:\\www.bing.com"  
