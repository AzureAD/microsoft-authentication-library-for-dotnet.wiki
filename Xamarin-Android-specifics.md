## Xamarin Android specific considerations

> this article is for MSAL.NET 3.x. If you are interested in MSAL.NET 2.x see [Xamarin Android specifics in MSAL.NET 2.x](Xamarin-Android-specifics-2x)

### Setting the parent activity

On Xamarin.Android, you need to set the parent activity so that the token gets back once the interaction has happened.

```CSharp
var authResult = AcquireTokenInteractive(scopes)
 .WithParentActivityOrWindow(parentActivity)
 .ExecuteAsync();
```

You can also set this at the PublicClientApplication level (in MSAL4.2+) via a callback.

```CSharp
// Requires MSAL.NET 4.2 or above
var pca = PublicClientApplicationBuilder
  .Create("<your-client-id-here>")
  .WithParentActivityOrWindow(() => parentActivity)
  .Build();
```

A recommendation is to use the CurrentActivityPlugin [here](https://github.com/jamesmontemagno/CurrentActivityPlugin).  Then your PublicClientApplication builder code would look like this:

```CSharp
// Requires MSAL.NET 4.2 or above
var pca = PublicClientApplicationBuilder
  .Create("<your-client-id-here>")
  .WithParentActivityOrWindow(() => CrossCurrentActivity.Current)
  .Build();
```

### Ensuring control goes back to MSAL once the interactive portion of the authentication flow ends
On Android, you need to override the `OnActivityResult` method of the `Activity` and call the SetAuthenticationContinuationEventArgs method of the AuthenticationContinuationHelper MSAL class.

```CSharp
protected override void OnActivityResult(int requestCode, 
                                         Result resultCode, Intent data)
{
 base.OnActivityResult(requestCode, resultCode, data);
 AuthenticationContinuationHelper.SetAuthenticationContinuationEventArgs(requestCode,
                                                                         resultCode,
                                                                         data);
}

```
That line ensures that the control goes back to MSAL once the interactive portion of the authentication flow ended.

### Update the Android manifest
The `AndroidManifest.xml` should contain the following values (under the Application node)
```CSharp
<activity android:name="microsoft.identity.client.BrowserTabActivity">
	<intent-filter>
		<action android:name="android.intent.action.VIEW" />
		<category android:name="android.intent.category.DEFAULT" />
		<category android:name="android.intent.category.BROWSABLE" />
		<data android:scheme="msal{client_id}" android:host="auth" />
         </intent-filter>
</activity>
```

## Optionally - use the embedded web view

By default MSAL.NET uses the system web browser, which enables you to get SSO with Web applications and other apps. In some rare cases you might want to specify that you want to use the embedded web view. For more details see [MSAL.NET uses a Web browser](MSAL.NET-uses-web-browser) and [Android system browser](Android-system-browser)

```CSharp
bool useEmbeddedWebView = !app.IsSystemWebViewAvailable;

var authResult = AcquireTokenInteractive(scopes)
 .WithParentActivityOrWindow(parentActivity)
 .WithEmbeddedWebView(useEmbeddedWebView)
 .ExecuteAsync();
```

## Sample illustrating Android specific properties

More details are provided in the [Android Specific Considerations](https://github.com/azure-samples/active-directory-xamarin-native-v2#android-specific-considerations) paragraph of the following sample's readme.md file:

Sample | Platform | Description 
------ | -------- | -----------
[https://github.com/Azure-Samples/active-directory-xamarin-native-v2](https://github.com/azure-samples/active-directory-xamarin-native-v2) | Xamarin iOS, Android, UWP | A simple Xamarin Forms app showcasing how to use MSAL to authenticate MSA and Azure AD via the AADD v2.0 endpoint, and access the Microsoft Graph with the resulting token. ![](https://github.com/Azure-Samples/active-directory-xamarin-native-v2/blob/master/ReadmeFiles/Topology.png)