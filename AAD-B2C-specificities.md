## Use MSAL.NET to sign-in users with social identities

You can use MSAL.NET to sign-in users with social identities by leveraging [Azure AD B2C](https://aka.ms/aadb2C). AAD B2C is built around the notion of policies, and this translates, in MSAL.NET, in providing an authority.

- when you instantiate the Public client application, you need to specify the policy in authority
- when you want to apply a policy, you need to call an override of `AcquireTokenAsync` containing an `authority` parameter

### Authority for a B2C tenant and policy

The authority to use will be $"https://login.microsoftonline.com/tfp/{tenant}/{policyName}" where tenant is the name of the Azure AD B2C tenant, and `policyName` the name of the policy to apply (for instance "b2c_1_susi" for sign-in/sing-up)

```CSharp
// Azure AD B2C Coordinates
public static string Tenant = "fabrikamb2c.onmicrosoft.com";
public static string ClientID = "90c0fe63-bcf2-44d5-8fb7-b8bbc0b29dc6";
public static string PolicySignUpSignIn = "b2c_1_susi";
public static string PolicyEditProfile = "b2c_1_edit_profile";
public static string PolicyResetPassword = "b2c_1_reset";

public static string AuthorityBase = $"https://login.microsoftonline.com/tfp/{Tenant}/";
public static string Authority = $"{AuthorityBase}{PolicySignUpSignIn}";
public static string AuthorityEditProfile = $"{AuthorityBase}{PolicyEditProfile}";
public static string AuthorityPasswordReset = $"{AuthorityBase}{PolicyResetPassword}";
```

### Instanciating the application
