# Using MSAL.NET with Unity IL2CPP (including HoloLens 2)

Unity IL2CPP scripting backend performs code optimization by doing code stripping - removing code and dependencies which it thinks are unused. This creates an issue when your code uses reflection. The code stripping tool cannot always detect those classes or members that are used with reflection. One recommended solution is to  add the following assemblies to the `Assets/Links.xml` in your project:

```XML
<assembly fullname="System" preserve="all" />
<assembly fullname="System.Core" preserve="all" />
```
[Unity Manual - Managed code stripping](https://docs.unity3d.com/Manual/ManagedCodeStripping.html#LinkXML) page has more detailed information about this behavior. See [[Bug] HoloLens 2 device code flow does not work #2231](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/2231) for additional information and discussion.