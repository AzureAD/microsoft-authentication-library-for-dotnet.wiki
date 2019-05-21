_Note: this feature is available from MSAL 3.1.0 onwards on .Net Core and .Net Standard, and from MSAL 3.1.1 on .Net Classic_

## Embedded vs System Web UI

MSAL is a multi-framework library and has framework specific code to host a browser in a UI control (e.g. on .Net Classic it uses WinForms, on Xamarin it uses native mobile controls etc.). This is called `embedded` web ui. 
MSAL is also able to kick off the default OS browser. 

Generally, we recommend that you use the platform default, and this is typically the system browser. The system browser is better at remembering the users that have logged in before. 

## Default OS Browser Experience

.NET Core (1.x and 2.x) and .NET Standard are not compatible with any UI framworks, so MSAL cannot host a browser on its own. It can however kick off the system browser 


## How to use the Default OS Browser

MSAL needs to listen on on `http://localhost:port` and intercept the code that AAD sends when the user is done authenticating. 

To achieve this: 

1. During app registration, configure `http://localhost` as a redirect uri (not currently supported by B2C)
2. When you construct your PubliClientApplication, specify this redirect uri:

```csharp
IPublicClientApplication pca = PublicClientApplicationBuilder
                            .Create("<CLIENT_ID>")
                             // or use a known port if you wish "http://localhost:1234"
                            .WithRedirectUri("http://localhost")  
                            .Build();
```
If you configure `http://localhost`, internally MSAL will find a random open port and use it.


## Linux ## 

On Linux, MSAL will open the default OS browser using the xdg-open tool. To troubleshoot, try to open a page on your Linux box e.g. xdg-open "https:\\www.bing.com"  


## WebUI by platform ##



| Framework        | Embedded | System | Default |
| ------------- |-------------| -----| ----- |
| .NET Classic     | Yes | Yes^ | Embedded |
| .NET Core     | No | Yes^ | System |
| .NET Standard | No | Yes^ | System |
| UWP | Yes | No** | Embedded |
| Xamarin.Android | Yes | Yes  | System |
| Xamarin.iOS | Yes | Yes  | System |
| Xamarin.Mac| Yes | Yes^ | Embedded |

^ Uses the Default OS Browser
** UWP network isolation does not allow MSAL to listen to a system browser