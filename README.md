# IdentityServer for .NET 10

This repository contains an updated version of **IdentityServer4** for **.NET 10** — a fully working authentication and authorization framework supporting OAuth2 and OpenID Connect.

> ⚠️ IdentityServer4 itself is no longer maintained in its original form. This fork/updated project targets .NET 10 and continues IdentityServer4‑style features for modern .NET apps.

## Overview

IdentityServer provides:

- OAuth 2.0 and OpenID Connect protocol support  
- Token issuance (JWT/reference tokens)  
- API protection and client authentication  
- ASP.NET Core Identity integration (optional)  
- Custom configuration of clients, resources, and scopes  

This version has been updated **to compile and run on .NET 10** and includes any compatibility fixes relevant to .NET 10.

## Features

✔ Compatible with **.NET 10**  
✔ OpenID Connect & OAuth2 flows  
✔ Extensible client and resource configuration  
✔ JWT and reference token support  
✔ ASP.NET Core Identity integration support (optional)  
✔ Example in‑memory and EF stores included  

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)  
- Visual Studio 2026 (18.0 or later) / Visual Studio Code / JetBrains Rider  
- Optional: a database supported by EF Core, for persisted grants & config stores

### Add it to your app

The libraries aren't published to NuGet. Reference the projects from your ASP.NET Core app:

```bash
dotnet add reference path/to/IdentityServer/IdentityServer.csproj
```

For the EF Core stores, also reference `IdentityServer.EntityFramework/IdentityServer.EntityFramework.csproj`.

### Minimal setup (in-memory configuration)

```csharp
using IdentityServer4.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddIdentityServer()
    .AddInMemoryIdentityResources(new IdentityResource[]
    {
        new IdentityResources.OpenId(),
        new IdentityResources.Profile(),
    })
    .AddInMemoryApiScopes(new[] { new ApiScope("api1") })
    .AddInMemoryClients(new[]
    {
        new Client
        {
            ClientId = "machine-client",
            AllowedGrantTypes = GrantTypes.ClientCredentials,
            ClientSecrets = { new Secret("change-me".Sha256()) },
            AllowedScopes = { "api1" },
        },
    })
    .AddDeveloperSigningCredential(); // development only: use AddSigningCredential(...) in production

var app = builder.Build();

app.UseIdentityServer();

app.Run();
```

The discovery document is then served at `/.well-known/openid-configuration`, and the client above can request a token from `/connect/token`.

### Database-backed stores (EF Core)

Replace the `AddInMemory...` calls with the EF Core stores and your EF Core database provider:

```csharp
builder.Services.AddIdentityServer()
    .AddConfigurationStore(options =>
        options.ConfigureDbContext = db => db.UseSqlServer(connectionString)) // or another EF Core provider
    .AddOperationalStore(options =>
    {
        options.ConfigureDbContext = db => db.UseSqlServer(connectionString);
        options.EnableTokenCleanup = true;
    })
    .AddSigningCredential(signingCertificate);
```

This repository doesn't ship EF Core migrations, so create them in your app for `ConfigurationDbContext` and `PersistedGrantDbContext`.

## Security fixes

IdentityServer4 is no longer maintained upstream, so advisories published against it (and against Duende IdentityServer, where the same code is affected) are fixed here:

| Advisory | Issue | Fix |
|---|---|---|
| [GHSA-55p7-v223-x366](https://github.com/advisories/GHSA-55p7-v223-x366) / CVE-2024-39694 | Open redirect: `IsLocalUrl` accepted return URLs such as `/\t/evil.com`, which browsers follow as `//evil.com` | Every character after the leading `/` or `~/` is checked for control characters |
| [GHSA-mv65-jhg4-3qh6](https://github.com/DuendeSoftware/products/security/advisories/GHSA-mv65-jhg4-3qh6) | mTLS client impersonation with a self-signed certificate carrying a client's subject name, and revoked certificates being accepted | A client certificate is only used after the certificate authentication scheme (`MutualTls.ClientCertificateAuthenticationScheme`, default `Certificate`) has accepted it; `X509Name` secrets never match self-signed certificates |
| [GHSA-478v-p4g7-f7g4](https://github.com/DuendeSoftware/products/security/advisories/GHSA-478v-p4g7-f7g4) | An access token whose audience equals a client ID was accepted as `id_token_hint`, allowing silent sign-out and redirect | Identity token validation rejects tokens with the access token `typ`, tokens with a `client_id` claim, and tokens without `sub` |
| [GHSA-rvv3-g6hj-g44x](https://github.com/advisories/GHSA-rvv3-g6hj-g44x), [GHSA-gpwp-5797-mjff](https://github.com/advisories/GHSA-gpwp-5797-mjff), [GHSA-6vhm-j9h7-f9gh](https://github.com/advisories/GHSA-6vhm-j9h7-f9gh) | AutoMapper 14 denial of service (patched AutoMapper versions are no longer MIT licensed) | AutoMapper removed; the EF store mappers are plain C# |

Behavior changes to be aware of:

- **mTLS**: register the certificate handler, e.g. `services.AddAuthentication().AddCertificate()`. Clients that use a self-signed certificate must use an `X509Thumbprint` secret (with `AllowedCertificateTypes` including `SelfSigned`) or a CA-issued certificate.
- **AutoMapper profiles** (`ClientMapperProfile`, `ApiResourceMapperProfile`, ...) no longer exist. Use the `ToModel()` / `ToEntity()` extension methods.
- **`ISystemClock` replaced by `TimeProvider`**: ASP.NET Core marked `ISystemClock` obsolete in .NET 8. Classes that took an `ISystemClock` in their constructor (`DefaultTokenService`, `TokenValidator`, `DefaultRefreshTokenService`, ...) now take a `TimeProvider`, so subclasses must update their constructors. `LocalApiAuthenticationHandler` no longer takes a clock. `AddIdentityServer()` registers `TimeProvider.System` unless you've registered your own. In tests you can register a fake one, for example `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing`. Unlike `SystemClock`, `TimeProvider` doesn't round down to whole seconds.
- **`X509CertificateBase64` client secrets** are now loaded with `X509CertificateLoader.LoadCertificate`, so they must contain a public X.509 certificate (DER or PEM). The old constructor also accepted a PKCS#12/PFX blob; that is now rejected.

Advisories for Duende-only features (DPoP, PAR, SAML, server-side sessions) don't apply, because those features aren't in this codebase.

## Tests

```bash
dotnet test
```

Tests use xUnit v3 on Microsoft.Testing.Platform (opted in through `global.json`).
