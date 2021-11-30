## Logging in MSAL
MSAL apps generate log messages that can help diagnose issues. An app can configure logging with a few lines of code, and have custom control over the level of detail and whether or not personal and organizational data is logged.

Create a logging callback:

```CSharp
void MyLoggingMethod(LogLevel level, string message, bool containsPii)
{
    Console.WriteLine($"MSAL {level} {containsPii} {message}");
}
```

Then provide the callback to `WithLogging` method when creating the `PublicClientApplication` or `ConfidentialClientApplication`:

```CSharp
var app = PublicClientApplicationBuilder.Create(config.ClientId)
          .WithLogging(MyLoggingMethod, LogLevel.Info,
                       enablePiiLogging: true, 
                       enableDefaultPlatformLogging: true)
          .Buid();
```

**Important:** exception messages are not captured if `enablePiiLogging` is set to `false` (PII is Personally Identifiable Information). If you need to contact support, please try to send **Verbose** logs with **PII**. **Do not post PII logs on GitHub!**

Example of logs - [logs with PII](files/example_logging_pii.txt) and [logs without PII](files/example_logging_no_pii.txt).

## Network traces

**Important:** Network traces typically contain PII information. Please remove sensitive details before posting on GitHub.

You can get a network trace using tools like [Fiddler](https://www.telerik.com/fiddler). 
If such tool is not possible to use, for example on mobile, you can modify the `HttpClient` used by MSAL to log the HTTP traffic. See example `HttpClient` with logging [here](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/blob/5a61d0c7adb2d30ffd6c61ac75501f7af1bfa063/tests/Microsoft.Identity.Test.Common/Core/Helpers/HttpSnifferClientFactory.cs#L11) (this should not be used in production, but only for logging). Custom `HttpClient` can be added as following: 

```csharp          
var msalPublicClient = PublicClientApplicationBuilder
       .Create(ClientId)
       .WithHttpClientFactory(new HttpSnifferClientFactory())
       .Build();
```

## Correlation ID

Logs help understand MSAL's behavior on the client side.

To understand what's happening on the service side, the team needs a correlation ID. This ID traces an authentication request through the various back-end services. 

The correlation ID can be obtained in three ways: 

1. From a successful authentication result - `AuthenticationResult.CorrelationId`.
2. From a service exception - `MsalServiceException.CorrelationId`.
3. By passing a custom correlation ID to `.WithCorrelationId(Guid)` builder method when building a token request. Use a different ID value for each request. Don't use a constant or we won't be able to differentiate requests.

## WAM logging

If you are using WAM, collect the MSAL verbose logs first. If more investigation is needed, follow: https://aka.ms/wamhot - this will use a tool created by Office that collects WAM traces. You can use the tool with any program.

## WAM network traces

If using Fiddler, please configure it as if capturing from an UWP app:

1. Enable AppContainer loopback in Fiddler UI -> WinConfig -> Exempt All -> Save Changes.
![image](https://user-images.githubusercontent.com/12273384/116380660-11677980-a80c-11eb-8989-bbf4985bde1c.png)

2. Enable HTTPS decryption, but exclude AD FS from HTTPS decryption: 
![image](https://user-images.githubusercontent.com/12273384/116380787-35c35600-a80c-11eb-88a2-210431148c0b.png)


## Personal Identifiable Information (PII) & Organizational Identifiable Information (OII)
By default, MSAL.NET logging does not capture or log any PII or OII. The library allows you to enable this by setting `enablePiiLogging` to `true` in `WithLogging` builder. By turning on PII or OII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements, in particular [GDPR](https://www.microsoft.com/en-us/trustcenter/privacy/gdpr/resources).

## Logging in MSAL.NET - detailed

In MSAL, logging is set per application at application creation using the `WithLogging` builder modifier. This method takes optional parameters:

- `logLevel` enables you to decide which level of logging you want. Setting it to `Error` will only log errors. The values are the constants of the [LogLevel](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identity.client.loglevel?view=azure-dotnet) enumeration.
- ``PiiLoggingEnabled`` enables you to decide if you want to log PII or not. By default this is set to false, so that your application is compliant with GDPR.
- ``LogCallback`` is set to a delegate that does the logging. If ``PiiLoggingEnabled`` is true, this method will receive the messages twice: once with the ``containsPii`` parameter equals false and the message without PII, and a second time with the ``containsPii`` parameter equals to true and the message might contain PII. In some cases (when the message does not contain PII), the message will be the same.
- ``DefaultLoggingEnabled`` enables the default logging for the platform. By default it's ``false``. If you set it to ``true`` it uses Event Tracing in Desktop/UWP applications, NSLog on iOS and logcat on Android.



