# Agent Identity Flow — MSAL .NET Developer Guide

This guide explains how to implement the **agent identity flow** in MSAL .NET using existing shipped APIs. No custom or experimental APIs are required — the pattern uses standard `ConfidentialClientApplication` instances with `AcquireTokenForClient`, `AcquireTokenByUserFederatedIdentityCredential`, and `AcquireTokenSilent`.

> If you're not already familiar with Federated Managed Identity (FMI), Federated Identity Credentials (FIC), and the three-leg agent identity flow, see the [Background: Concepts & Protocol](#background-concepts--protocol) section at the end of this document.

## Contents

- [MSAL .NET Implementation](#msal-net-implementation)
  - [Step 1: Create the Blueprint CCA](#step-1-create-the-blueprint-cca)
  - [Step 2: Create an Agent CCA (one per agent)](#step-2-create-an-agent-cca-one-per-agent)
  - [Step 3: Acquire an App-Only Token (No User Context)](#step-3-acquire-an-app-only-token-no-user-context)
  - [Step 4: Acquire a User-Scoped Token (With User Context)](#step-4-acquire-a-user-scoped-token-with-user-context)
  - [Step 5: Retrieve Cached Tokens (Silent Calls)](#step-5-retrieve-cached-tokens-silent-calls)
- [Complete Example: Multi-Agent Scenario](#complete-example-multi-agent-scenario)
- [Cache Behavior Summary](#cache-behavior-summary)
- [Known Limitations](#known-limitations)
- [Background: Concepts & Protocol](#background-concepts--protocol)

---

## MSAL .NET Implementation

### Architecture: 1 Blueprint CCA + N Agent CCAs

The recommended pattern uses **separate `ConfidentialClientApplication` instances** to naturally isolate token caches:

- **1 Blueprint CCA** — holds the real credential (certificate) and handles Leg 1 for all agents
- **1 Agent CCA per agent** — uses a `WithClientAssertion` callback that chains back to the blueprint CCA for its credential

This separation means each CCA has its own in-memory token cache, which avoids cache key collisions without any special configuration.

### Step 1: Create the Blueprint CCA

The blueprint CCA is a standard confidential client that owns the certificate credential:

```csharp
using Microsoft.Identity.Client;

string blueprintClientId = "YOUR_BLUEPRINT_CLIENT_ID";
string tenantId          = "YOUR_TENANT_ID";
X509Certificate2 cert    = /* load your certificate */;

IConfidentialClientApplication blueprintCca = ConfidentialClientApplicationBuilder
    .Create(blueprintClientId)
    .WithCertificate(cert, sendX5C: true)
    .WithAuthority($"https://login.microsoftonline.com/{tenantId}")
    .Build();
```

> **Why `sendX5C: true`?** This enables Subject Name + Issuer (SN+I) authentication, which is required for FMI flows. Without it, Entra ID will reject the Leg 1 token request.

### Step 2: Create an Agent CCA (one per agent)

Each agent CCA uses `WithClientAssertion` with an async callback. The callback internally performs Leg 1 by calling `AcquireTokenForClient` on the blueprint CCA with `WithFmiPath`. Because `AcquireTokenForClient` has built-in caching, subsequent invocations of the callback return the cached T1 without hitting the network:

```csharp
string agentAppId = "YOUR_AGENT_APP_ID";

IConfidentialClientApplication agentCca = ConfidentialClientApplicationBuilder
    .Create(agentAppId)
    .WithClientAssertion(async (AssertionRequestOptions options) =>
    {
        // Leg 1: Get or refresh the FMI token (T1) for this agent.
        // AcquireTokenForClient caches T1 automatically — this only
        // hits the network on the first call or when T1 expires.
        AuthenticationResult leg1 = await blueprintCca
            .AcquireTokenForClient(new[] { "api://AzureADTokenExchange/.default" })
            .WithFmiPath(agentAppId)
            .ExecuteAsync(options.CancellationToken)
            .ConfigureAwait(false);

        return leg1.AccessToken;
    })
    .WithAuthority($"https://login.microsoftonline.com/{tenantId}")
    .Build();
```

> **Multiple agents?** Create one agent CCA per agent app ID. Each can share the same `blueprintCca` — the `fmi_path` parameter ensures Leg 1 tokens are cached independently per agent.

### Step 3: Acquire an App-Only Token (No User Context)

If your agent only needs app-level access (no user involvement), call `AcquireTokenForClient` on the agent CCA with the downstream API scope. The assertion callback handles Leg 1 (FMI token acquisition) transparently behind the scenes:

```csharp
// The assertion callback acquires/refreshes T1 automatically.
// The AcquireTokenForClient call exchanges T1 for an app token
// scoped to the downstream API.
AuthenticationResult appToken = await agentCca
    .AcquireTokenForClient(new[] { "https://graph.microsoft.com/.default" })
    .ExecuteAsync();

// Use appToken.AccessToken for downstream API calls
```

> This is the simplest agent identity scenario — no instance token (T2) or user token is involved. The agent proves its identity to the downstream API directly.

### Step 4: Acquire a User-Scoped Token (With User Context)

To act on behalf of a user, you need two explicit calls: first acquire the agent's **instance token** (T2) by calling `AcquireTokenForClient` with the `api://AzureADTokenExchange` scope, then exchange T2 for a user-scoped token via `AcquireTokenByUserFederatedIdentityCredential`:

```csharp
string userUpn = "user@contoso.com";
string[] scopes = new[] { "https://graph.microsoft.com/.default" };

// Leg 2: Get the agent's instance token (T2).
// The assertion callback handles Leg 1 (T1) automatically.
AuthenticationResult leg2 = await agentCca
    .AcquireTokenForClient(new[] { "api://AzureADTokenExchange/.default" })
    .ExecuteAsync();

// Leg 3: Exchange T2 + user identity for a user-scoped token
AuthenticationResult userToken = await ((IByUserFederatedIdentityCredential)agentCca)
    .AcquireTokenByUserFederatedIdentityCredential(scopes, userUpn, leg2.AccessToken)
    .ExecuteAsync();

// Use userToken.AccessToken for downstream API calls on behalf of the user
```

> **Important**: `AcquireTokenByUserFederatedIdentityCredential` always contacts the identity provider — it does not check the cache before making a network request (see [Known Limitations](#2-userfic-always-contacts-the-identity-provider)). Call it **once** per user to populate the cache, then use `AcquireTokenSilent` for all subsequent requests.

### Step 5: Retrieve Cached Tokens (Silent Calls)

Each token type has a different retrieval pattern for subsequent calls:

| Token | How to retrieve silently |
|-------|------------------------|
| **T1** (FMI token) | Automatic — the assertion callback calls `AcquireTokenForClient` on the blueprint CCA, which checks cache first |
| **T2** (instance token) | Call `AcquireTokenForClient` on the agent CCA again — it checks cache first |
| **User token** | Use `AcquireTokenSilent` with the user's `IAccount` |

```csharp
// For user tokens: retrieve from cache using the account identifier
IAccount account = await agentCca
    .GetAccountAsync(userToken.Account.HomeAccountId.Identifier);

AuthenticationResult cachedUserToken = await agentCca
    .AcquireTokenSilent(scopes, account)
    .ExecuteAsync();
```

> **Tip**: Prefer `GetAccountAsync(identifier)` over filtering `GetAccountsAsync()` by UPN — it avoids case-sensitivity issues and is more reliable in multi-account scenarios. Store `userToken.Account.HomeAccountId.Identifier` after the initial `AcquireTokenByUserFederatedIdentityCredential` call for later retrieval.

---

## Complete Example: Multi-Agent Scenario

This example shows a reusable `AgentTokenService` class that manages the blueprint CCA and any number of agent CCAs, with methods for one-time setup, per-agent CCA creation, and per-request token acquisition:

```csharp
using System;
using System.Collections.Concurrent;
using System.Security.Cryptography.X509Certificates;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Identity.Client;

/// <summary>
/// Manages the blueprint-to-agent token flow using the multi-CCA pattern.
/// Create one instance per blueprint application and reuse it for the
/// lifetime of your service — CCA instances and their caches are long-lived.
/// </summary>
public class AgentTokenService
{
    private static readonly string[] FicScopes = { "api://AzureADTokenExchange/.default" };

    private readonly IConfidentialClientApplication _blueprintCca;
    private readonly string _authority;
    private readonly ConcurrentDictionary<string, IConfidentialClientApplication> _agentCcas = new();

    /// <summary>
    /// One-time setup: creates the blueprint CCA that owns the real credential
    /// and will handle Leg 1 for all agents.
    /// </summary>
    public AgentTokenService(string blueprintClientId, string tenantId, X509Certificate2 cert)
    {
        _authority = $"https://login.microsoftonline.com/{tenantId}";

        _blueprintCca = ConfidentialClientApplicationBuilder
            .Create(blueprintClientId)
            .WithCertificate(cert, sendX5C: true)
            .WithAuthority(_authority)
            .Build();
    }

    /// <summary>
    /// Gets or creates an agent CCA for the given agent app ID.
    /// Each agent CCA's assertion callback chains back to the blueprint
    /// CCA for Leg 1, and caches are isolated per agent automatically.
    /// </summary>
    public IConfidentialClientApplication GetOrCreateAgentCca(string agentAppId)
    {
        return _agentCcas.GetOrAdd(agentAppId, id =>
            ConfidentialClientApplicationBuilder
                .Create(id)
                .WithClientAssertion(async (AssertionRequestOptions options) =>
                {
                    var leg1 = await _blueprintCca
                        .AcquireTokenForClient(FicScopes)
                        .WithFmiPath(id)
                        .ExecuteAsync(options.CancellationToken)
                        .ConfigureAwait(false);
                    return leg1.AccessToken;
                })
                .WithAuthority(_authority)
                .Build());
    }

    /// <summary>
    /// Acquires an app-only token for the given agent (no user context).
    /// The assertion callback handles Leg 1 transparently.
    /// </summary>
    public async Task<AuthenticationResult> AcquireAppTokenAsync(
        string agentAppId,
        string[] scopes,
        CancellationToken cancellationToken = default)
    {
        var agentCca = GetOrCreateAgentCca(agentAppId);

        return await agentCca
            .AcquireTokenForClient(scopes)
            .ExecuteAsync(cancellationToken)
            .ConfigureAwait(false);
    }

    /// <summary>
    /// Acquires a user-scoped token for the given agent and user (Legs 1-3).
    /// Returns the token and stores the account in the agent CCA's cache
    /// for later silent retrieval.
    /// </summary>
    public async Task<AuthenticationResult> AcquireUserTokenAsync(
        string agentAppId,
        string[] scopes,
        string userUpn,
        CancellationToken cancellationToken = default)
    {
        var agentCca = GetOrCreateAgentCca(agentAppId);

        // Leg 2: instance token (T2) — cached on repeat calls
        var leg2 = await agentCca
            .AcquireTokenForClient(FicScopes)
            .ExecuteAsync(cancellationToken)
            .ConfigureAwait(false);

        // Leg 3: user-scoped token
        return await ((IByUserFederatedIdentityCredential)agentCca)
            .AcquireTokenByUserFederatedIdentityCredential(scopes, userUpn, leg2.AccessToken)
            .ExecuteAsync(cancellationToken)
            .ConfigureAwait(false);
    }

    /// <summary>
    /// Silently retrieves a cached user token. Call this for all requests
    /// after the initial AcquireUserTokenAsync call for a given user.
    /// </summary>
    public async Task<AuthenticationResult> AcquireUserTokenSilentAsync(
        string agentAppId,
        string[] scopes,
        string accountIdentifier,
        CancellationToken cancellationToken = default)
    {
        var agentCca = GetOrCreateAgentCca(agentAppId);

        var account = await agentCca
            .GetAccountAsync(accountIdentifier)
            .ConfigureAwait(false);

        if (account == null)
            throw new InvalidOperationException(
                $"No cached account found for identifier '{accountIdentifier}'. " +
                "Call AcquireUserTokenAsync first to populate the cache.");

        return await agentCca
            .AcquireTokenSilent(scopes, account)
            .ExecuteAsync(cancellationToken)
            .ConfigureAwait(false);
    }
}
```

### Usage

```csharp
// --- One-time setup (application startup) ---
X509Certificate2 cert = /* load your certificate */;

var tokenService = new AgentTokenService(
    blueprintClientId: "YOUR_BLUEPRINT_CLIENT_ID",
    tenantId:          "YOUR_TENANT_ID",
    cert);

string[] graphScopes = { "https://graph.microsoft.com/.default" };

// --- App-only: agent gets a Graph token with no user context ---
var appToken = await tokenService.AcquireAppTokenAsync("AGENT_APP_ID", graphScopes);
// Use appToken.AccessToken for API calls

// --- User flow: agent acts on behalf of a user ---
var userToken = await tokenService.AcquireUserTokenAsync(
    "AGENT_APP_ID", graphScopes, "user@contoso.com");
// Use userToken.AccessToken for user-scoped API calls

// Store the identifier for later silent calls
string accountId = userToken.Account.HomeAccountId.Identifier;

// --- Subsequent requests: silent retrieval from cache ---
var cached = await tokenService.AcquireUserTokenSilentAsync(
    "AGENT_APP_ID", graphScopes, accountId);
```

---

## Cache Behavior Summary

The multi-CCA pattern provides natural cache isolation with no special configuration:

| Token | Cache location | Key components | Isolation mechanism |
|-------|---------------|----------------|-------------------|
| T1 (FMI) | Blueprint CCA app cache | `blueprintClientId` + scope + `fmi_path` | `fmi_path` differentiates per agent |
| T2 (instance) | Agent CCA app cache | `agentAppId` + scope | Separate CCA instance per agent |
| User token | Agent CCA user cache | `homeAccountId` + `agentAppId` + scope | Different users → different `homeAccountId`; different agents → different CCA |

**Token refresh**: When a cached access token expires, `AcquireTokenSilent` uses the refresh token and the agent CCA's assertion callback (which chains back to the blueprint) to obtain a fresh access token. This works automatically.

**Removing a user**: Calling `RemoveAsync(account)` on an agent CCA removes only that user's tokens (access token, refresh token, ID token, account). Other users' tokens and the agent's app-level tokens (T2) are unaffected.

---

## Known Limitations

### 1. OID-based user identification not yet supported

`AcquireTokenByUserFederatedIdentityCredential` currently only accepts a UPN (`string username`). If you need to identify users by object ID (OID) instead, this overload is not yet available. A `Guid userObjectId` overload is planned for a future release.

**Workaround**: Use the user's UPN. If you only have the OID, resolve it to a UPN via Microsoft Graph first.

### 2. UserFIC always contacts the identity provider

`AcquireTokenByUserFederatedIdentityCredential` does not check the cache before calling Entra ID — it always sends a network request. The result *is* cached, so `AcquireTokenSilent` works for subsequent calls. This matches the behavior of `AcquireTokenInteractive` and is by design.

**Recommended pattern**: Call `AcquireTokenByUserFederatedIdentityCredential` once per user to populate the cache, then use `AcquireTokenSilent` for all subsequent requests.

---

## Background: Concepts & Protocol

This section provides background on the underlying Entra ID features and the wire-level protocol. If you're already familiar with Federated Managed Identity (FMI), Federated Identity Credentials (FIC), and the three-leg flow, you can skip this section.

### Federated Managed Identity (FMI)

Federated Managed Identity is an Entra ID feature that lets a parent application (the **blueprint**) delegate its identity to child applications (the **agents**). The blueprint proves its identity to Entra ID and requests a scoped token for a specific agent. This FMI token (T1) allows the agent to act as itself — with its own `client_id` and permissions — without ever holding a secret of its own.

### Federated Identity Credential (FIC / UserFIC)

A Federated Identity Credential is a trust relationship that allows an external token to be exchanged for an Entra ID token. In the **user_fic** grant type, an application presents both an assertion proving its identity and a user identifier, and Entra ID issues a token scoped to that user — without interactive authentication.

### The Three-Leg Protocol

The agent identity flow consists of three token requests, each building on the previous result:

```
Leg 1: Blueprint → Entra ID        (FMI token acquisition)
  ├─ grant_type: client_credentials
  ├─ client_id:  blueprintClientId
  ├─ credential: blueprint's certificate
  ├─ scope:      api://AzureADTokenExchange/.default
  ├─ fmi_path:   agentAppId
  └─ Returns:    T1 (FMI token scoped to the agent)

Leg 2: Agent → Entra ID            (instance token acquisition)
  ├─ grant_type: client_credentials
  ├─ client_id:  agentAppId
  ├─ credential: T1 (from Leg 1, used as client_assertion)
  ├─ scope:      api://AzureADTokenExchange/.default
  └─ Returns:    T2 (agent instance token)

Leg 3: Agent → Entra ID            (user-scoped token acquisition)
  ├─ grant_type: user_fic
  ├─ client_id:  agentAppId
  ├─ credential: T1 (from Leg 1, used as client_assertion)
  ├─ assertion:  T2 (from Leg 2, used as user_federated_identity_credential)
  ├─ username:   userUpn
  ├─ scope:      downstream API scopes (e.g. https://graph.microsoft.com/.default)
  └─ Returns:    User-scoped access token
```

**App-only variant**: If your agent only needs app-level access (no user context), call `AcquireTokenForClient` on the agent CCA with the downstream API scope directly — the assertion callback handles Leg 1 transparently, and no explicit Leg 2 or Leg 3 is needed.
