
## AcquireTokenInteractive crashes on UWP app for ARM64

### Symptom
On ARM64 (for example a Surface Pro X) , if the app crashes with an unrecoverable exception in SharedLibrary.dll

### Workaround

add this to the csproj:
```Xml
<UseDotNetNativeSharedAssemblyFrameworkPackage>false</UseDotNetNativeSharedAssemblyFrameworkPackage>
```