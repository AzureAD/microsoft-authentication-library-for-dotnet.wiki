When using the default OS browser, MSAL needs to listen on on `http:\\localhost:port` and intercept the code that AAD sends when the user is done authenticating. 

To achieve this: 

1. During app registration, configure `http:\\localhost` as a redirect uri (not currently supported in B2C)


## Linux ## 

On Linux, MSAL will open the default OS browser using the xdg-open tool. To trouleshoot, try to open a page on your Linux box e.g. xdg-open "https:\\www.bing.com"  
