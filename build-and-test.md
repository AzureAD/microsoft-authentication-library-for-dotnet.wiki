### Repo Archived

This repo is archived. MSAL.net is being released from the https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/ repository. Please read the contribution guide there https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/ADAL-.NET-Build-&-Run




This is article explains how to build and test MSAL.Net. MSAL.NET is not just built and tested in visual studio as it's a multi-targeted project.

### Initial build of MSAL.Net
We recommend that you use Visual Studio 2017 with Xamarin, .Net Core and UWP installed. 

To see a full list of required components, [click here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/Visual-Studio-2017-Required-Components)
> Important node: 
ADAL.Net uses a multi-targeting projects to generate assemblies for several platforms. There are issues with the Nuget package manager in Visual Studio 2017, not recognizing nuget packages in the MSAL.NET project. Therefore you'd want to restore the nuget packages using this command line:

```
$ msbuild MSAL.sln /t:restore 
```

you can then either build MSAL.Net in Visual Studio or from the command line:
```
$ msbuild MSAL.sln /t:build /p:configuration=release 
```

### To run the unit tests:
```
vstest.console tests\Test.MSAL.NET.Unit\bin\release\net45\Test.MSAL.NET.Unit.dll
```

