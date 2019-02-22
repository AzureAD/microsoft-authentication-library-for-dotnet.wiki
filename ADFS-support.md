## ADFS support in MSAL.NET

MSAL.Net supports the [OpenID Connect Standard](https://openid.net/connect). Therefore:

- MSAL.NET supports talking to Azure AD, whether for managed users (users managed in Azure AD), or federated users (users managed by another identity provider, federated with Azure AD). In the case of federated users, the federation can happen through ADFS, but MSAL.NET does not know about this, as far as it’s concerned, it talks to ADFS.
- MSAL.NET will soon support ADFS 2019 (PR is [ADFS Compatability with MSAL #834](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/pull/834)), which is/will be Open ID Connect compliant after a service pack is applied to Windows Server.

MSAL.NET **does not** support a direct connection to ADFS 2016 (which is not OIDC compliant), whereas ADAL.NET was supporting it.