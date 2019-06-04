
## Member not found at runtime

### The issue

You are using MSAL.NET with Unity, the application build fine, but at runtime, you get messages that some members don't exist in MSAL.NET's code:

```Text
Error on deserializing read-only members in the class: No set method for property 'Claims' in type 'Microsoft.Identity.Client.OAuth2.OAuth2ResponseBase'.
  at System.Runtime.Serialization.DataContract+DataContractCriticalHelper.ThrowInvalidDataContractException (System.String message, System.Type type) [0x00000] in <00000000000000000000000000000000>:0 
  at System.Runtime.Serialization.DataContract.ThrowInvalidDataContractException (System.String message, System.Type type) [0x00000] in <00000000000000000000000000000000>:0 
```

### Cause and solution

When working on IL2CPP backend - it is connected to IL2CPP stripping the assemblies.

Add a `link.xml` file in your `Assets` folder, it should contain:
```XML
<linker><assembly fullname="Microsoft.Identity.Client" preserve="all"/></linker>
```

### See also

[#1185](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/1185)
