There are times when you need to take a dependency on a non official version of MSAL: 

- an MSAL developer hands has put in a fix for a bug and would like you to validate it
- you want to try out a nightly MSAL build from [MyGet](https://www.myget.org/feed/aad-clients-nightly/package/nuget/Microsoft.Identity.Client)
- you are making changes to MSAL on your own, package MSAL and want to try it out with an app

## Install a package from a different source 

Easiest is to use local folder as a nuget source - see details in this [SO post](https://stackoverflow.com/questions/10240029/how-do-i-install-a-nuget-package-nupkg-file-locally)  (from my experience you don't need to use `nuget init` and `nuget add` for simple scenarios like this)

You can also [configure the package manager](https://docs.microsoft.com/en-gb/nuget/hosting-packages/overview) to consume packages from MyGet 

## What not to do 

- do not unzip the nupkg file (yes, it's just a zip) and take a reference to the MSAL.dll; you might reference the wrong one as there lots of frameworks and the framework matching algorithms are complicated.
- do not try to copy-paste and rename the new package over an existing package in the NuGet cache - you'll have problems moving away from the non-official version back to an official version

## Check the signatures

You should always check that a package is signed, in this case MSAL has to be signed by Microsoft. NuGet and MyGet will display this, and you can always check a package with [this tool](https://www.microsoft.com/en-us/p/nuget-package-explorer/9wzdncrdmdm3?activetab=pivot%3Aoverviewtab). Microsoft will always sign both packages and DLLs inside packages, even for non-official releases. 


