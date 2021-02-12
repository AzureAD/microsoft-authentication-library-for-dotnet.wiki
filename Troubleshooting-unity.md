
## Member not found at runtime

### The issue

You are using MSAL.NET with Unity, the application build fine, but at runtime, you get messages that some members don't exist in MSAL.NET's code:

```Text
Error on deserializing read-only members in the class: No set method for property 'Claims' in type 'Microsoft.Identity.Client.OAuth2.OAuth2ResponseBase'.
  at System.Runtime.Serialization.DataContract+DataContractCriticalHelper.ThrowInvalidDataContractException (System.String message, System.Type type) [0x00000] in <00000000000000000000000000000000>:0 
  at System.Runtime.Serialization.DataContract.ThrowInvalidDataContractException (System.String message, System.Type type) [0x00000] in <00000000000000000000000000000000>:0 
```

### Cause and solution

The issue comes from Unity IL2CPP. When optimizing code (using code stripping), it removes needed dependencies for reflection to work (because it can't properly detect that usage). The MSAL.NET team investigated removing reflection related code from MSAL but it proved to be very impractical. Unity themselves have this documented in their [docs Managed code stripping](https://docs.unity3d.com/Manual/ManagedCodeStripping.html#LinkXML) and recommend to use Link XML method as one of the solutions to this issue. This is our recommendation as well.

Add a `link.xml` file in your `Assets` folder, it should contain:
```XML
<linker><assembly fullname="Microsoft.Identity.Client" preserve="all"/></linker>
```

### See also

[#1185](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/1185)
