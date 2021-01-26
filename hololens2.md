# Using MSAL.NET with Unity IL2CPP (including HoloLens 2)

When working with Unity, you'll need to add the following lines to the `Assets/Links.xml`:

```XML
<assembly fullname="System" preserve="all" />
<assembly fullname="System.Core" preserve="all" />
```

For details see [[Bug] HoloLens 2 device code flow does not work #2231](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/2231)