
#### Choosing between ADAL.NET (Azure AD V1) and MSAL.NET (Azure AD V2)
The picture below shows the scenarios where you want to use MSAL.NET: 
when you want the users of the application to sign-in with Azure AD (work and school accounts), Microsoft (personal) accounts (MSA) or [Azure AD B2C](aka.ms/aadb2c). 
![image](https://user-images.githubusercontent.com/13203188/37057063-1076865a-217e-11e8-862b-e2211642175d.png)

However, you still need to use ADAL.NET if your application needs to sign-in users with Active Directory Federation Services ([ADFS](https://docs.microsoft.com/en-us/windows-server/identity/active-directory-federation-services))

Also, before choosing to use MSAL.NET you might want to read [Should I use the v2.0 endpoint?](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-limitations); in particular, the restrictions as of today.

#### Moving from apps using ADAL.NET (Azure AD V1) to using MSAL.NET (Azure AD V2)
If you are already familiar with the V1 endpoint (and ADAL.NET), you might want to read [What's different about the v2.0 endpoint?](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-compare), and the picture below gives a a few insights into what is different between ADAL.NET and MSAL.NET
![image](https://user-images.githubusercontent.com/13203188/37241832-04d26a46-2460-11e8-8401-d97434317d6f.png)
