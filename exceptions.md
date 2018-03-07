#### Exceptions in MSAL.NET
The exceptions are a bit different in MSAL.NET distinguishing between client exceptions and service exceptions. Also, the error codes are, in MSAL.NET, directly static string members of the exception class itself  The "Ui Required" is proposed as a specialization of ``MsalServiceException`` named ``MsalUiRequiredException``. The corresponding class diagram is the following:

![image](https://user-images.githubusercontent.com/13203188/37082863-968a8892-21e5-11e8-981a-2b1000f45da4.png)
