## Xamarin Android specific considerations
### Ensuring control goes back to MSAL once the interactive portion of the authentication flow ends
On Android, you need to override the `OnActivityResult` method of the `Activity` and call the SetAuthenticationAgentContinuationEventArgs method of the AuthenticationAgentContinuationHelper MSAL class.

```CSharp
protected override void OnActivityResult(int requestCode, 
                                         Result resultCode, Intent data)
{
 base.OnActivityResult(requestCode, resultCode, data);
 AuthenticationAgentContinuationHelper.SetAuthenticationAgentContinuationEventArgs(requestCode,
                                                                                   resultCode,
                                                                                   data);
}

```
That line ensures that the control goes back to MSAL once the interactive portion of the authentication flow ended.

### Setting the parent activity
You will need to ensure that AcquireTokenAsync is called with the right `UIParent` to ensure that the authentication flows occur in the context of the current activity

## Sample illustrating Android specific properties
More details are provided in the [Android Specific Considerations](https://github.com/azure-samples/active-directory-xamarin-native-v2#android-specific-considerations) paragraph of the following sample's readme.md file:

Sample | Platform | Description 
------ | -------- | -----------
[https://github.com/Azure-Samples/active-directory-xamarin-native-v2](https://github.com/azure-samples/active-directory-dotnet-native-uwp-v2) | Xamarin iOS, Android, UWP | A simple Xamarin Forms app showcasing how to use MSAL to authenticate MSA and Azure AD via the AADD v2.0 endpoint, and access the Microsoft Graph with the resulting token. ![](https://github.com/Azure-Samples/active-directory-xamarin-native-v2/blob/master/ReadmeFiles/Topology.png)