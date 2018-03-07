This is article explains how to build and test MSAL.Net. MSAL.NET is not just built and tested in visual studio as it's a multi-targeted project.

## Build MSAL.NET
1. First open the Developer command prompt as administrator
1. Change the branch to dev
1. Run the following command: `msbuild MSAL.sln /t:restore /p:configuration=release` - this will restore the nuget packages needed for the project.
1. Now run `msbuild MSAL.sln /t:build /p:configuration=release` - this will build the project.
1. Then you can build it inside visual studio no problems.

## Test MSAL.Net 
When you try to run a test project, or run the tests, you will get the following exception: `System.IO.FileLoadException: 'Could not load file or assembly 'Microsoft.Identity.Client, Version=0.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' or one of its dependencies. Strong name validation failed. (Exception from HRESULT: 0x8013141A)'`

To fix this follow these steps
1. Open a Developer command prompt in administrator mode.
2. Go to the bin/debug folder of the selected test project.
3. Run the following command to fix this dll issue: sn.exe -Vr Microsoft.Identity.Client.dll
4. Now you can run the tests !

When you are done, you might want to re-enable strong name verification:
5. Run the following command to fix this dll issue: sn.exe -Vu Microsoft.Identity.Client.dll

