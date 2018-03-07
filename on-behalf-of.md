### Getting tokens on behalf of a user (Service to service calls)
Web API cannot have any user interaction, and therefore when a web API (labeled "first Web API") needs to call another WebAPI (named "second Web API") in the name of a user, it needs to use the "On Behalf Of" OAuth 2.0 flow, which is one of the flows described in details in [Daemon or Server Application to Web API](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios) (along with the client credential flows that you have already seen).
This flow is a confidential client flow, and therefore the first web API provides client credentials (client secret or certificate). However, it will also provide another parameter named the client assertion: this time, the first web API will receive a bearer token and send it to Azure AD by embedding it into a user assertion to request another token to the downstream API.

#### Web API getting a token on behalf of a user in MSAL.NET
In MSAL.NET, the mechanism is very similar. The client credentials are, of course, already passed at the construction of the ``ConfidentialClientApplication``, and all the first Web API needs to do else is:
- Create a User assertion (the code is the same as for ADAL.NET)

![image](https://user-images.githubusercontent.com/13203188/37082180-afc4b708-21e3-11e8-8af8-a6dcbd2dfba8.png)

- Call one of the overrides of ``AcquireTokenOnBehalfOfAsync``, which takes a ``UserAssertion`` parameter

![image](https://user-images.githubusercontent.com/13203188/37082196-bc727314-21e3-11e8-8f0f-2ac81c9b955c.png)
