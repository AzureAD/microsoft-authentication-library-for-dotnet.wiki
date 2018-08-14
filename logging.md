## Personal Identifiable Information (PII) & Organizational Identifiable Information (OII)
By default, MSAL.NET logging does not capture or log any PII or OII. The library allows you to turn this on (See ``PiiLoggingEnabled`` below). By turning on PII or OII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements and in particular [GDPR](https://www.microsoft.com/en-us/trustcenter/privacy/gdpr/resources).


## Logging in MSAL.NET

### Types involved in Logging

In MSAL.NET, there is public class named ``Logger`` (or ``MsalLoggerSettings`` for MSAL.NET 2.x). You will need to:
- Set the logging level you expect
- Set if you want to see PII information logged or not (by default it's not)
- Set the ``LogCallback`` to a method of the proper signature

The picture below presents the types involved in logging in MSAL 1.x
![image](https://user-images.githubusercontent.com/13203188/37083135-7fbd06c0-21e6-11e8-9935-c878b5c12ddc.png)

whereas this one presents the types involved in logging in MSAL 2.x
![image](https://user-images.githubusercontent.com/13203188/44099362-be33bb54-9fe2-11e8-8a4d-e0657ccdcd52.png)

You can set the following properties on the static class named ``Logger`` (in MSAL 1.x) or ``MsalLoggerSettings`` for (in MSAL.NET 2.x):
- ``Level`` enables you to decide which level of logging you want. Setting it to Errors will only get errors
- ``PiiLoggingEnabled`` enables you to decide if you want to log PII or not. By default this is set to false, so that your application is compliant with GDPR.
- ``LogCallback`` is set to a delegate that does the logging. If ``PiiLoggingEnabled`` is true, this method will receive the messages twice: once with the ``containsPii`` parameter equals false and the message without PII, and a second time with the ``containsPii`` parameter equals to true and the message might contain PII. In some cases (when the message does not contain PII), the message will be the same.


### Example

#### Sample for Logging in MSAL 1.x

Here is an example of logging code for MSAL 1.x:

```CSharp
class Program
 {
  private static void Log(Logger.LogLevel level, string message, bool containsPii)
  {
     if (containsPii)
     {
        Console.ForegroundColor = ConsoleColor.Red;
     }
     Console.WriteLine($"{level} {message}");
     Console.ResetColor();
  }

  static void Main(string[] args)
  {
    PublicClientApplication application = new PublicClientApplication("<clientID>");
    Logger .LogCallback = Log;
    Logger.Level = Logger.LogLevel.Info;
    Logger.PiiLoggingEnabled = true;
    AuthenticationResult result = application.AcquireTokenAsync(
                                                 new string[] { "User.Read" })
      .Result;
  }
 }

```
#### Sample for Logging in MSAL 2.x

Here is the same code in MSAL.2.x

```CSharp
class Program
 {
  private static void Log(MsalLogLevel level, string message, bool containsPii)
  {
     if (containsPii)
     {
        Console.ForegroundColor = ConsoleColor.Red;
     }
     Console.WriteLine($"{level} {message}");
     Console.ResetColor();
  }

  static void Main(string[] args)
  {
    PublicClientApplication application = new PublicClientApplication("<clientID>");
    MsalLoggerSettings.LogCallback = Log;
    MsalLoggerSettings.Level = MsalLogLevel.Info;
    MsalLoggerSettings.PiiLoggingEnabled = true;
    AuthenticationResult result = application.AcquireTokenAsync(
                                                 new string[] { "User.Read" })
      .Result;
  }
 }

```


You can also disable the default logging by setting ``MsalLoggerSettings.DefaultLoggingEnabled`` to ``false``  