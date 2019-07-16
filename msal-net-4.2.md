# MSAL.NET 4.2 will release

We are excited to announce the release of MSAL.NET 4.2 which brings a number of new features

- Broker support for Xamarin iOS and Xamarin Android, 
- Startup performance improvements, 
- [Better control of user experience when invalid grant](#new-classification-property-on-msaluirequiredexception-enables-you-to-provide-a-better-user-experience-in-your-apps): A new property named `Classification` on `MsalUiRequiredException` to help you providing an optimal user experience when you receive an invalid grant error.- Better usability of the API on Xamarin  

## Broker support on Xamarin.iOS

### What are brokers?

Brokers are applicaitons provided by Microsoft on Android and iOS (Microsoft Authenticator on iOS and Android, InTune Company Portal on Android). They enable:

- Single-Sign-On, 
- device identification, which is required by some conditional access policies, 
- and application identification verification (required by MAM)

### When do you 

If you build an application that needs to work in tenants where conditional access is enabled, or if you want your users can benefit from a better experience, you should enable brokers. This is simple. you'll need to call `WithBroker()` at the construction of the application. See TODO https://aka.ms/msal-net-brokers for more information on platform specific settings required to enable the broker.

```CSharp
IPublicClientApplication application = PublicClientApplicationBuilder.Create(clientId)
  .WithDefaultRedirectUri()
  .WithBroker()
  .Build();
```