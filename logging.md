## Logging in MSAL

You write your own logging callback:

```CSharp
void MyLoggingMethod(LogLevel level, string message, bool containsPii)
{
    Console.WriteLine($"MSAL {level} {containsPii} {message}");
}
```

Then you provide the callback when you create the `PublicClientApplication` or `ConfidentialClientApplication`:

```CSharp
var app = PublicClientApplicationBuilder.Create(config.ClientId)
          .WithLogging(MyLoggingMethod, LogLevel.Info,
                       enablePiiLogging: true, 
                       enableDefaultPlatformLogging: true)
          .Buid();
```

*Important*: exception messages are not captured if enablePiiLogging is set to false (PII = personal identifiable info). If you need to contact support, please try to send PII logs. Do not post PII logs on GitHub!

Example logs: [logs with pii example](files/example_logging_pii.txt) and [logs without pii example](files/example_logging_no_pii.txt) 

## Network traces

**Important**: Network traces typically contain PII information. Please remove sensitive details before posting on GitHub.

You can get a network trace using tools like [Fiddler](https://www.telerik.com/fiddler). 
If such a tool is not possible to use, for example on mobile, you can modify the HttpClient used by MSAL to log the HTTP traffic. Example HttpClient with logging [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/blob/5a61d0c7adb2d30ffd6c61ac75501f7af1bfa063/tests/Microsoft.Identity.Test.Common/Core/Helpers/HttpSnifferClientFactory.cs#L11) (this should not be used in production, but only for logging) and usage: 

```csharp          
var msalPublicClient = PublicClientApplicationBuilder
       .Create(ClientId)
       .WithHttpClientFactory(new HttpSnifferClientFactory())
       .Build();
```

## Correlation ID

Logs help understand MSAL's behaviour, client side.

To understand what's happening on the service side, the team needs a `correlation id`. This traces an authentication request through the various back-end services. 

The correlation ID can be obtained in 3 ways: 

1. From a successful auth result `AuthenticationResult.CorrelationId`
2. From a service service exception `MsalServiceException.CorrelationId`
3. You can start the auth flow by passing your own correlation Id `.WithCorrelationId(Guid)`. Don't use a constant or we won't be able to differentiate requests.


## Personal Identifiable Information (PII) & Organizational Identifiable Information (OII)
By default, MSAL.NET logging does not capture or log any PII or OII. The library allows you to turn this on (See ``PiiLoggingEnabled`` below). By turning on PII or OII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements and in particular [GDPR](https://www.microsoft.com/en-us/trustcenter/privacy/gdpr/resources).

## Logging in MSAL.NET - detailed

In MSAL, logging is set per application at app creation using the .WithLogging builder modifier. This method takes optional parameters:

- ``Level`` enables you to decide which level of logging you want. Setting it to Errors will only get errors
- ``PiiLoggingEnabled`` enables you to decide if you want to log PII or not. By default this is set to false, so that your application is compliant with GDPR.
- ``LogCallback`` is set to a delegate that does the logging. If ``PiiLoggingEnabled`` is true, this method will receive the messages twice: once with the ``containsPii`` parameter equals false and the message without PII, and a second time with the ``containsPii`` parameter equals to true and the message might contain PII. In some cases (when the message does not contain PII), the message will be the same.
- ``DefaultLoggingEnabled`` enables the default logging for the platform. By default it's ``false``. If you set it to ``true`` it uses Event Tracing in Desktop/UWP applications, NSLog on iOS and logcat on Android.


### Types involved in Logging

In MSAL.NET, there is public class named ``Logger``. You will need to:
- Set the ``LogCallback`` to a method of the proper signature to process and possibly display or store the log messages the way you want.
- Set the logging level you expect
- Set if you want to see PII information logged or not (by default it's not)

The picture below presents the types involved in logging in MSAL 1.x
![image](https://user-images.githubusercontent.com/13203188/37083135-7fbd06c0-21e6-11e8-9935-c878b5c12ddc.png)

whereas this one presents the types involved in logging in MSAL 2.x. They are the same except that the `LogLevel` enumeration is no longer a nested type of `Logger`
![image](https://user-images.githubusercontent.com/13203188/44194274-c4afe300-a135-11e8-8671-28f0c67a1a37.png)

You can set the following properties on the static class named ``Logger``:
- ``Level`` enables you to decide which level of logging you want. Setting it to Errors will only get errors
- ``PiiLoggingEnabled`` enables you to decide if you want to log PII or not. By default this is set to false, so that your application is compliant with GDPR.
- ``LogCallback`` is set to a delegate that does the logging. If ``PiiLoggingEnabled`` is true, this method will receive the messages twice: once with the ``containsPii`` parameter equals false and the message without PII, and a second time with the ``containsPii`` parameter equals to true and the message might contain PII. In some cases (when the message does not contain PII), the message will be the same.
- ``DefaultLoggingEnabled`` enables the default logging for the platform. By default it's ``false``. If you set it to ``true`` it uses Event Tracing in Desktop/UWP applications, NSLog on iOS and logcat on Android.


