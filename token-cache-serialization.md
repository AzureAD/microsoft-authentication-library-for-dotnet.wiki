### Token Cache
In ADAL.NET like in MSAL.NET, a token cache is provided by default. The serialization is provided by default by the ADAL and MSAL libraries for a certain number of platforms where a secure storage is available for a user as part of the platform. This is for instance the case of UWP, Xamarin.iOS, Xamarin.Android. In the case of .NET Framework and .NET core, libraries also provide a default cache but this only lasts for the duration of the application. To understand why, remember that ADAL|MSAL .NET desktop/core applications can be Web applications or Web API, which might use some specific caches mechanisms like databases. To have a persistent token cache application in .NET Desktop or Core developers need to customize the serialization. The way to do it, is different in ADAL.NET and MSAL.NET, though.

#### Custom token cache serialization in MSAL.NET
The classes involved in TokenCache serialization are the following:
- ``TokenCache``. MSAL.NET exposes for this class way less public methods and properties than ADAL.NET. Also it's a sealed class and the token cache "events" delegates (as in the case of ADAL.NET) are not available directly in TokenCache, but are defined in an extension class: ``TokenCacheExtensions`` (see below)
- ``TokenCacheNotification`` and the associated even args ``TokenCacheNotificationArgs``. Here again the ``TokenCacheNotificationArgs`` only provides the ``ClientId`` of the application and a reference to the user for which the token is available
- ``TokenCacheExtensions``* which is unique to MSAL.NET, provides extension methods for the TokenCache, that application developers need to use only when overriding the serialization.

![image](https://user-images.githubusercontent.com/13203188/37083057-3dc4a566-21e6-11e8-86a4-34de333fe820.png)

You probably understood it, in MSAL.NET, the idea is this time that the application developer won't inherit from ``TokenCache`` (it's sealed), but, given an instance of Token cache, s/he will set delegates on the token cache to react to ``BeforeAccess`` and ``AfterAccess`` "events". The`` BeforeAccess`` delegate is responsible to deserialize the cache, whereas the AfterAccess is responsible of serializing the cache. 
Below is an example of a naive implementation of custom serialization of a token cache (here the user token cache for a public client application).
The constructor gets the token cache by calling ``TokenCacheHelper.GetUserCache()``

```CSharp
PublicClientApplication _clientApp = new PublicClientApplication(ClientId, Authority, 
                                               TokenCacheHelper.GetUserCache());

```
This helper class looks like the following. It 

```CSharp
static class TokenCacheHelper
 {

  /// <summary>
  /// Get the user token cache
  /// </summary>
  /// <returns></returns>
  public static TokenCache GetUserCache()
  {
   if (usertokenCache == null)
   {
    usertokenCache = new TokenCache();
    usertokenCache.SetBeforeAccess(BeforeAccessNotification);
    usertokenCache.SetAfterAccess(AfterAccessNotification);
   }
   return usertokenCache;
  }

  static TokenCache usertokenCache;

  /// <summary>
  /// Path to the token cache
  /// </summary>
  public static string CacheFilePath = System.Reflection.Assembly.GetExecutingAssembly().Location + "msalcache.txt";

  private static readonly object FileLock = new object();

  public static void BeforeAccessNotification(TokenCacheNotificationArgs args)
  {
   lock (FileLock)
   {
    args.TokenCache.Deserialize(File.Exists(CacheFilePath)
        ? File.ReadAllBytes(CacheFilePath)
        : null);
   }
  }

  public static void AfterAccessNotification(TokenCacheNotificationArgs args)
  {
   // if the access operation resulted in a cache update
   if (args.TokenCache.HasStateChanged)
   {
    lock (FileLock)
    {
     // reflect changesgs in the persistent store
     File.WriteAllBytes(CacheFilePath, args.TokenCache.Serialize());
     // once the write operation takes place restore the HasStateChanged bit to filse
     args.TokenCache.HasStateChanged = false;
    }
   }
  }
 }

```