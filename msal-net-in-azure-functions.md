When using MSAL.NET in Azure functions, it can happen that libraries are not copied to the directory.

You can add `<_FunctionsSkipCleanOutput>true</_FunctionsSkipCleanOutput>` to your .csproj file to prevent that.

See details in Azure/azure-functions-host#5894