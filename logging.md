## Personal Identifiable Information (PII) & Organizational Identifiable Information (OII)
By default, MSAL.NET logging does not capture or log any PII or OII. The library allows you to turn this on (See ``PiiLoggingEnabled`` below). By turning on PII or OII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements and in particular [GDPR](https://www.microsoft.com/en-us/trustcenter/privacy/gdpr/resources).


## Logging in MSAL.NET
In MSAL.NET, there is public class named ``Logger``. You will need to:
- Set the logging level you expect
- Set if you want to see PII information logged or not (by default it's not)
- Set the ``LogCallback`` to a method of the proper signature

![image](https://user-images.githubusercontent.com/13203188/37083135-7fbd06c0-21e6-11e8-9935-c878b5c12ddc.png)

You can set the following properties on the Logger static class:
- ``Level`` enables you to decide which level of logging you want. Setting it to Errors will only get errors
- ``PiiLoggingEnabled`` enables you to decide if you want to log PII or not. By default this is set to false, so that your application is compliant with GDPR.
- ``LogCallback`` is set to a delegate that does the logging. If ``PiiLoggingEnabled`` is true, this method will receive the messages twice: once with the ``containsPii`` parameter equals false and the message without PII, and a second time with the ``containsPii`` parameter equals to true and the message might contain PII. In some cases (when the message does not contain PII), the message will be the same.
Here is an example of logging code:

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