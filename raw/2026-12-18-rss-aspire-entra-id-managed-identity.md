---
source: "https://devblogs.microsoft.com/aspire/aspire-entra-id-integration/"
title: "Microsoft Entra ID in Aspire 17: No secrets, no hard-coded redirect URIs"
author: "Eric Erhardt"
date_published: "2026-12-15"
date_clipped: "2026-12-18"
category: ".NET Ecosystem"
source_type: "rss"
additional_categories: ["Azure & Cloud", "Security & Ethical Hacking"]
---

# Microsoft Entra ID in Aspire 17: No secrets, no hard-coded redirect URIs

Adding Microsoft Entra ID sign-in to an app has never been a one-step process. You open the Microsoft Entra admin center and create an app registration. You copy the tenant ID and client ID into your app’s configuration. You create a client secret, paste it into user secrets, and put a reminder on your calendar for when it expires. Then you type in a redirect URI like `https://localhost:7123/auth/callback` and hope nobody changes the port. And when it’s time to deploy to Azure, you get to do most of it all over again, with a different URL and, ideally, something better than a client secret.

Earlier this year, Jean-Marc Prieur showed how to [secure Aspire apps with Microsoft Entra ID](https://devblogs.microsoft.com/aspire/securing-dotnet-aspire-apps-with-microsoft-entra-id/) by using AI skills to automate those steps. That gets you up and running fast, but the app registrations still live outside of your app, and a client secret still ends up in user secrets. Meanwhile, Aspire already knows your app’s endpoints, how it gets deployed, and which managed identity it runs as. So why can’t the AppHost take care of the Entra ID side, too?

Starting with Aspire 17, it can. The new Microsoft Entra ID hosting integration lets you model app registrations right in your AppHost. Aspire creates the app registration, registers your redirect URIs, gives your app a credential that isn’t a secret you have to manage, and passes your app all the settings it needs. The main idea behind the integration is:

> Your app registration is part of your app, so it belongs in your AppHost, right next to everything else.

![Diagram showing the AppHost creating and configuring an Entra ID app registration and passing its settings to your app](https://devblogs.microsoft.com/aspire/wp-content/uploads/sites/90/2026/12/entra-id-overview.webp)

**Tip**

Prefer to start from a complete app instead? The Aspire Entra ID starter template already has Entra ID set up, with a frontend that signs users in and calls both a backend API and Microsoft Graph. Create it with:

```bash
aspire new --template-repository https://github.com/Azure/aspire-templates --template-path templates/aspire-entra-starter
```

In this post, I’ll start with a normal Aspire app that has an ASP.NET Core web app, and add Entra ID to it step by step. We’ll sign users in, call Microsoft Graph, run it locally, and deploy it to Azure. Along the way, I’ll show that the same approach works for a Node.js app, too.

## Add an app registration to your AppHost

Start by adding the [Aspire.Hosting.Azure.EntraId](https://www.nuget.org/packages/Aspire.Hosting.Azure.EntraId) package to your existing AppHost:

```bash
aspire add azure-entraid
```

**Note**

The Microsoft Entra ID integration is in preview in Aspire 17. The package is a prerelease version, and its APIs might change before it’s stable.

Then add an app registration and reference it from your web app:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var entraWeb = builder.AddEntraIdApplication("entra-web");

var web = builder.AddDotnetProject("web", "../Web/Web.csproj")
    .WithExternalHttpEndpoints()
    .WithReference(entraWeb);

builder.Build().Run();
```

```typescript
import { createBuilder } from './.aspire/modules/aspire.mjs';

const builder = await createBuilder();

const entraWeb = await builder.addEntraIdApplication('entra-web');

const web = await builder.addDotnetProject('web', '../Web/Web.csproj')
    .withExternalHttpEndpoints()
    .withReference(entraWeb);

await builder.build().run();
```

`AddEntraIdApplication` adds an app registration that Aspire creates for you, along with its service principal. Under the covers, the app registration is just another Azure resource. When the AppHost starts, Aspire creates it through [local Azure provisioning](https://aspire.dev/integrations/cloud/azure/local-provisioning/), so the setup is the same as for any other Azure resource: pick a subscription and a location, and sign in with the Azure CLI. Keep in mind that the app registration is created in the tenant that owns the subscription you pick. If you use a subscription from a separate development tenant, that’s where the app registration lives, and that’s the tenant your users sign in to.

Once it’s created, the app registration shows up in the Aspire dashboard like any other resource. Its properties include the tenant ID and client ID, and it links straight to the app registration in the Azure portal. This is an easy way to see exactly what Aspire created for you.

![Aspire dashboard showing the entra-web resource with its App registration link and its tenant and client IDs](https://devblogs.microsoft.com/aspire/wp-content/uploads/sites/90/2026/12/dashboard-entra-web.png)

`WithReference` passes the app registration’s settings to the web app as environment variables. For .NET projects, the names follow the `AzureAd__{Key}` pattern, such as `AzureAd__TenantId` and `AzureAd__ClientId`. .NET configuration maps these to the `AzureAd` section that [Microsoft.Identity.Web](https://learn.microsoft.com/entra/msal/dotnet/microsoft-identity-web/) reads by default, so the web app’s code doesn’t contain hard-coded IDs. Add the Microsoft.Identity.Web package to the web app:

```bash
dotnet add package Microsoft.Identity.Web
```

Then set up sign-in from configuration:

```csharp
builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration);
```

Apps written in other languages, like Node.js or Python, and apps running in containers, get uppercase snake case names that start with the resource name instead, such as `ENTRA_WEB_TENANT_ID` and `ENTRA_WEB_CLIENT_ID`. A Node.js app using [MSAL Node](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-node) reads them directly:

```javascript
import { ConfidentialClientApplication } from '@azure/msal-node';

const msal = new ConfidentialClientApplication({
  auth: {
    clientId: process.env.ENTRA_WEB_CLIENT_ID,
    authority: `${process.env.ENTRA_WEB_INSTANCE}${process.env.ENTRA_WEB_TENANT_ID}`,
  },
});
```

**Note**

The integration creates and configures app registrations and passes their settings to your apps. It doesn’t add authentication middleware or protect your routes. That’s still the job of Microsoft.Identity.Web, or the equivalent library for your app’s language.

If you ran this right now and tried to sign in, it wouldn’t work. Entra ID doesn’t know where to send the user after they sign in. Let’s fix that.

## Redirect URIs without hard-coding them

After a user signs in, Entra ID only redirects back to URIs that are registered on the app registration. This is an important security feature, but it also makes setting up sign-in harder. The URI has to match exactly, and your app’s URL is different on your machine, on your teammate’s machine, and in Azure. Hard-coding `https://localhost:7123` works right up until it doesn’t.

The thing is, the AppHost already knows your app’s URL. So instead of typing it in, you tell Aspire which endpoint to use and which callback paths your app handles:

```csharp
entraWeb.WithRedirectUris(web.GetEndpoint("https"), "/signin-oidc", "/signout-callback-oidc");
```

```typescript
await entraWeb.withRedirectUris(web.getEndpoint('https'), { callbackPaths: ['/signin-oidc', '/signout-callback-oidc'] });
```

`/signin-oidc` and `/signout-callback-oidc` are the default callback paths of ASP.NET Core’s OpenID Connect handler, which Microsoft.Identity.Web uses. Aspire doesn’t discover the paths on its own, so if you change them in your app, change them here too.

What gets registered depends on what you’re doing with the AppHost:

- **When you run the AppHost**, Aspire registers your app’s local URL, the same one you open in your browser. That works even with randomly assigned ports and friendly `*.dev.localhost` host names.
- **When you publish or deploy**, Aspire registers the URL your app gets in Azure, such as your container app’s public address. The app needs a public HTTPS endpoint for this, which is why the example calls `WithExternalHttpEndpoints`.

Either way, there’s no URL to copy and nothing to update when it changes.

If the URL that users see is different from your app’s endpoint, for example behind a gateway, a reverse proxy, or a custom domain, you can pass a host name parameter or the full redirect URIs instead. See [Redirect URIs and sign-in](https://aspire.dev/integrations/security/microsoft-entra-id/redirect-uris-and-sign-in/) for those options.

## Authenticate your app without secrets

The web app can now sign users in. But a web app that redeems authorization codes, or that acquires tokens to call an API like Microsoft Graph, is a *confidential client*. It needs to prove its own identity to Entra ID with a client credential.

Most of the time, that credential is a client secret. Secrets are easy to leak, whether they’re pasted into a chat message or accidentally checked into a repository. They also expire, so someone has to remember to rotate them. I’d rather not have a secret at all.

Aspire 17 adds two methods that give your app a credential without a secret, one for local development and one for Azure:

```csharp
var entraWeb = builder.AddEntraIdApplication("entra-web")
    .RunWithLocalDeveloperCertificateCredential()
    .PublishWithFederatedManagedIdentityCredential();
```

```typescript
const entraWeb = await builder.addEntraIdApplication('entra-web')
    .runWithLocalDeveloperCertificateCredential()
    .publishWithFederatedManagedIdentityCredential();
```

The names follow a convention you might recognize from other Aspire APIs, like `RunAsExisting` and `PublishAsExisting`. `Run*` methods only apply when you run the AppHost, and `Publish*` methods only apply when you publish or deploy. Together, they give your app a credential in both places, and you never touch a secret.

### Locally: a short-lived developer certificate

`RunWithLocalDeveloperCertificateCredential` tells Aspire to create a self-signed certificate when the AppHost starts. Aspire registers only the certificate’s public key on the app registration, and passes the certificate to your app as a client credential. Microsoft.Identity.Web picks it up from configuration, so there’s no code to change.

The certificate is intentionally short-lived. It expires after two days, and Aspire rotates it after one day, the next time you start the AppHost. For the details, see [Local developer certificate](https://aspire.dev/integrations/security/microsoft-entra-id/client-credentials/#local-developer-certificate).

**Caution**

Only use the developer certificate with a development app registration. Each run replaces the certificate credentials on the app registration, and the local certificate can authenticate as that app. Never point it at a production app registration. The tenant-scoped resource suffix, which I’ll cover later in this post, helps keep the two apart.

### In Azure: managed identity federation

Once your app is deployed, you don’t want a certificate sitting around either. Apps in Azure already have something better: a managed identity.

`PublishWithFederatedManagedIdentityCredential` connects the two. When you publish, each app that references the app registration gets a user-assigned managed identity. That’s either one you gave it with `WithAzureUserAssignedIdentity`, or one that Aspire creates for it. Aspire then adds a [federated identity credential](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity) to the app registration that trusts that managed identity.

Your app receives the managed identity’s client ID in its `ClientCredentials` configuration, with the source type set to `SignedAssertionFromManagedIdentity`. At run time, Microsoft.Identity.Web gets a token from the managed identity and uses it as the client assertion when it requests tokens as your app registration. **No secret is stored anywhere, and there’s nothing to rotate.**

Here’s how the two methods line up:

| Method | When you run the AppHost | When you publish or deploy |
| --- | --- | --- |
| `RunWithLocalDeveloperCertificateCredential` | Creates a short-lived certificate credential | Not used |
| `PublishWithFederatedManagedIdentityCredential` | Not used | Trusts the app’s user-assigned managed identity |

If you need something else, such as a client secret, a certificate in Azure Key Vault, or a certificate from the machine’s certificate store, those options are available too. See [Client credentials](https://aspire.dev/integrations/security/microsoft-entra-id/client-credentials/) for the full list.

## Call Microsoft Graph

Signing users in is usually only half of the story. Most apps want to do something on behalf of the user once they’re signed in, such as calling Microsoft Graph. Let’s have our app read the signed-in user’s profile.

First, declare the permission the app needs in the AppHost:

```csharp
using Aspire.Hosting.Azure;

var entraWeb = builder.AddEntraIdApplication("entra-web")
    .WithApiPermissions(EntraIdApi.MicrosoftGraph, EntraIdApiPermission.Delegated("User.Read"))
    .RunWithLocalDeveloperCertificateCredential()
    .PublishWithFederatedManagedIdentityCredential();
```

```typescript
import { EntraIdWellKnownApi } from './.aspire/modules/aspire.mjs';

const entraWeb = await builder.addEntraIdApplication('entra-web')
    .withExternalApiPermissions(EntraIdWellKnownApi.MicrosoftGraph, [{ name: 'User.Read' }])
    .runWithLocalDeveloperCertificateCredential()
    .publishWithFederatedManagedIdentityCredential();
```

`EntraIdApi.MicrosoftGraph` is a well-known API. Aspire knows Microsoft Graph’s common permissions by name, so you write `User.Read` instead of looking up a GUID. Azure Resource Manager and Azure Storage are built in as well, and you can define any other API by its application ID.

A delegated permission lets the app act on behalf of the signed-in user. If the app also needs to act as itself, for example in a background job, add an application permission such as `EntraIdApiPermission.Application("User.Read.All")`. Application permissions always need an administrator’s consent.

Which brings up an important distinction: **declaring a permission doesn’t grant it**. `WithApiPermissions` only adds `User.Read` to the app registration’s **API permissions** list. Users are asked to consent the first time the app requests the permission, unless an administrator already consented for everyone. If you want Aspire to grant consent for the whole tenant, so that nobody is prompted, you opt in explicitly with `WithAdminConsent`:

```csharp
entraWeb.WithAdminConsent(EntraIdApi.MicrosoftGraph, EntraIdApiPermission.Delegated("User.Read"));
```

```typescript
await entraWeb.withExternalApiAdminConsent(EntraIdWellKnownApi.MicrosoftGraph, [{ name: 'User.Read' }]);
```

Declaration and consent are separate on purpose. Nothing gets granted to your entire tenant unless you ask for it. Granting tenant-wide consent also requires a privileged identity, which I’ll come back to in the permissions section.

Referencing the app registration now also gives the web app a `DownstreamApis` entry for Microsoft Graph:

| Setting | Value |
| --- | --- |
| `DownstreamApis__MicrosoftGraph__BaseUrl` | `https://graph.microsoft.com/v1.0` |
| `DownstreamApis__MicrosoftGraph__Scopes__0` | `https://graph.microsoft.com/User.Read` |

That’s exactly the shape that the Microsoft Graph SDK’s `GraphServiceClient` expects when you register it with the [Microsoft.Identity.Web.GraphServiceClient](https://www.nuget.org/packages/Microsoft.Identity.Web.GraphServiceClient) package. Add that package to the web app too:

```bash
dotnet add package Microsoft.Identity.Web.GraphServiceClient
```

Then enable token acquisition and add Microsoft Graph from configuration:

```csharp
builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration)
    .EnableTokenAcquisitionToCallDownstreamApi([$"{builder.Configuration["AzureAd:ClientId"]}/.default"])
    .AddMicrosoftGraph(builder.Configuration.GetSection("DownstreamApis:MicrosoftGraph"))
    .AddInMemoryTokenCaches();

builder.Services.AddAuthorization();
```

The scope passed to `EnableTokenAcquisitionToCallDownstreamApi` is the app’s own `.default` scope. When an app requests its own `.default` scope at sign-in, Entra ID asks the user to consent to every permission on the app registration. In other words, users consent to everything the AppHost declared with `WithApiPermissions` in a single sign-in, and the app can then get tokens for each API without prompting again. If you later add a permission for a second API, the app’s code doesn’t change.

Then call Microsoft Graph on behalf of the signed-in user:

```csharp
app.MapGet("/me", async (GraphServiceClient graphClient) =>
{
    try
    {
        var me = await graphClient.Me.GetAsync();
        return Results.Ok(new { me?.DisplayName, me?.Mail });
    }
    catch (MicrosoftIdentityWebChallengeUserException)
    {
        // No token for this user in the cache, so sign them in again.
        return Results.Challenge(authenticationSchemes: [OpenIdConnectDefaults.AuthenticationScheme]);
    }
}).RequireAuthorization();

app.Run();
```

The `catch` block matters more than it looks. The sign-in cookie can outlive the token cache. For example, the in-memory cache is empty after the app restarts, but the user’s cookie still says they’re signed in. When that happens, Microsoft.Identity.Web throws `MicrosoftIdentityWebChallengeUserException`, and challenging the user sends them back through sign-in to get a new token. In MVC controllers and Razor Pages, the `[AuthorizeForScopes]` attribute does this for you.

Notice what isn’t in the app’s code: the Microsoft Graph URL, the scope, and the client ID. All of it comes from the AppHost.

## Deploy to Azure

Here’s the whole AppHost:

```csharp
using Aspire.Hosting.Azure;

var builder = DistributedApplication.CreateBuilder(args);

builder.AddAzureContainerAppEnvironment("env");

var entraWeb = builder.AddEntraIdApplication("entra-web")
    .WithApiPermissions(EntraIdApi.MicrosoftGraph, EntraIdApiPermission.Delegated("User.Read"))
    .RunWithLocalDeveloperCertificateCredential()
    .PublishWithFederatedManagedIdentityCredential();

var web = builder.AddDotnetProject("web", "../Web/Web.csproj")
    .WithExternalHttpEndpoints()
    .WithReference(entraWeb);

entraWeb.WithRedirectUris(web.GetEndpoint("https"), "/signin-oidc", "/signout-callback-oidc");

builder.Build().Run();
```

```typescript
import { createBuilder, EntraIdWellKnownApi } from './.aspire/modules/aspire.mjs';

const builder = await createBuilder();

await builder.addAzureContainerAppEnvironment('env');

const entraWeb = await builder.addEntraIdApplication('entra-web')
    .withExternalApiPermissions(EntraIdWellKnownApi.MicrosoftGraph, [{ name: 'User.Read' }])
    .runWithLocalDeveloperCertificateCredential()
    .publishWithFederatedManagedIdentityCredential();

const web = await builder.addDotnetProject('web', '../Web/Web.csproj')
    .withExternalHttpEndpoints()
    .withReference(entraWeb);

await entraWeb.withRedirectUris(web.getEndpoint('https'), { callbackPaths: ['/signin-oidc', '/signout-callback-oidc'] });

await builder.build().run();
```

The only addition is `AddAzureContainerAppEnvironment`, from the [Aspire.Hosting.Azure.AppContainers](https://www.nuget.org/packages/Aspire.Hosting.Azure.AppContainers) package, which you add with `aspire add azure-appcontainers`. Run `aspire deploy`, and Aspire:

- Creates or updates the `entra-web` app registration along with the rest of your Azure resources.
- Creates a user-assigned managed identity for the `web` container app, and adds a federated identity credential to the app registration that trusts it.
- Registers `https://{web-fqdn}/signin-oidc` and `https://{web-fqdn}/signout-callback-oidc` as redirect URIs.
- Skips `RunWithLocalDeveloperCertificateCredential`, because it only applies when you run locally.

The container app receives the same `AzureAd` and `DownstreamApis` settings as it did locally. The only difference is its client credential: the managed identity instead of the developer certificate. The same AppHost and the same app code work in both places, and there isn’t a secret anywhere.

## Not just .NET: a Node.js app

Everything so far has been .NET on the app side, but nothing about the app registration is .NET-specific. To prove it, let’s swap the ASP.NET Core app for a Node.js app that does the same thing: sign the user in and read their profile from Microsoft Graph.

First, add the JavaScript hosting integration with `aspire add javascript`. Then replace the `web` project with a Node.js app. The `entra-web` app registration stays exactly the same:

```csharp
var web = builder.AddNodeApp("web", "../NodeWeb", "server.js")
    .WithHttpEndpoint(env: "PORT")
    .WithExternalHttpEndpoints()
    .WithReference(entraWeb);

entraWeb.WithRedirectUris(web.GetEndpoint("http"), "/auth/redirect");
```

```typescript
const web = await builder.addNodeApp('web', '../NodeWeb', 'server.js')
    .withHttpEndpoint({ env: 'PORT' })
    .withExternalHttpEndpoints()
    .withReference(entraWeb);

await entraWeb.withRedirectUris(web.getEndpoint('http'), { callbackPaths: ['/auth/redirect'] });
```

The redirect URIs change with the app. The Node.js app handles sign-in at `/auth/redirect` instead of `/signin-oidc`, and the next time you run the AppHost, Aspire updates the app registration to match. The app also only serves plain HTTP, and that’s fine. Locally, Aspire registers `http://localhost:{port}/auth/redirect`, and Entra ID allows `http` redirect URIs for `localhost`. When you deploy, Azure Container Apps adds TLS in front of the app, so Aspire registers `https://web.{domain}/auth/redirect` instead.

As we saw earlier, a Node.js app gets its settings as uppercase snake case environment variables that start with `ENTRA_WEB_`:

| Variable | When you run the AppHost | When you deploy |
| --- | --- | --- |
| `ENTRA_WEB_INSTANCE`, `ENTRA_WEB_TENANT_ID`, `ENTRA_WEB_CLIENT_ID` | Set | Set |
| `ENTRA_WEB_CLIENT_CREDENTIALS_0_SOURCE_TYPE` | `Base64Encoded` | `SignedAssertionFromManagedIdentity` |
| `ENTRA_WEB_CLIENT_CREDENTIALS_0_BASE64_ENCODED_VALUE` | The developer certificate, as a base64-encoded PFX | Not set |
| `ENTRA_WEB_CLIENT_CREDENTIALS_0_MANAGED_IDENTITY_CLIENT_ID` | Not set | The managed identity’s client ID |
| `ENTRA_WEB_DOWNSTREAM_APIS_MICROSOFT_GRAPH_BASE_URL` | `https://graph.microsoft.com/v1.0` | `https://graph.microsoft.com/v1.0` |
| `ENTRA_WEB_DOWNSTREAM_APIS_MICROSOFT_GRAPH_SCOPES_0` | `https://graph.microsoft.com/User.Read` | `https://graph.microsoft.com/User.Read` |

In .NET, Microsoft.Identity.Web turned those settings into a credential for us. In Node.js, we use [MSAL Node](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-node) and do that mapping ourselves. It’s a little more code, but it’s just reading environment variables. The one wrinkle is the developer certificate: MSAL Node wants a PEM private key and a thumbprint, and Node.js can’t read a PFX file on its own, so the app uses [node-forge](https://github.com/digitalbazaar/forge) to convert it. When deployed, a token from the managed identity, through [@azure/identity](https://learn.microsoft.com/javascript/api/overview/azure/identity-readme), becomes the client assertion, just like in .NET:

```javascript
import crypto from "node:crypto";
import forge from "node-forge";
import { ConfidentialClientApplication, InteractionRequiredAuthError } from "@azure/msal-node";
import { ManagedIdentityCredential } from "@azure/identity";

const env = process.env;

function getClientCredential() {
  switch (env.ENTRA_WEB_CLIENT_CREDENTIALS_0_SOURCE_TYPE) {
    // Running locally: the short-lived developer certificate, as a base64-encoded PFX.
    case "Base64Encoded": {
      const pfx = forge.pkcs12.pkcs12FromAsn1(
        forge.asn1.fromDer(forge.util.decode64(env.ENTRA_WEB_CLIENT_CREDENTIALS_0_BASE64_ENCODED_VALUE)));
      const { cert } = pfx.getBags({ bagType: forge.pki.oids.certBag })[forge.pki.oids.certBag][0];
      const { key } = pfx.getBags({ bagType: forge.pki.oids.pkcs8ShroudedKeyBag })[forge.pki.oids.pkcs8ShroudedKeyBag]?.[0]
        ?? pfx.getBags({ bagType: forge.pki.oids.keyBag })[forge.pki.oids.keyBag][0];
      return {
        clientCertificate: {
          thumbprintSha256: new crypto.X509Certificate(forge.pki.certificateToPem(cert)).fingerprint256.replaceAll(":", ""),
          privateKey: forge.pki.privateKeyInfoToPem(forge.pki.wrapRsaPrivateKey(forge.pki.privateKeyToAsn1(key))),
        },
      };
    }
    // Deployed: a token from the app's managed identity is the client assertion.
    case "SignedAssertionFromManagedIdentity": {
      const identity = new ManagedIdentityCredential({ clientId: env.ENTRA_WEB_CLIENT_CREDENTIALS_0_MANAGED_IDENTITY_CLIENT_ID });
      return {
        clientAssertion: async () => (await identity.getToken("api://AzureADTokenExchange/.default")).token,
      };
    }
    default:
      throw new Error("No supported client credential is configured.");
  }
}

const msal = new ConfidentialClientApplication({
  auth: {
    clientId: env.ENTRA_WEB_CLIENT_ID,
    authority: `${env.ENTRA_WEB_INSTANCE}${env.ENTRA_WEB_TENANT_ID}`,
    ...getClientCredential(),
  },
});
```

I’m not showing the `/auth/signin` and `/auth/redirect` routes here. They’re standard MSAL Node sign-in code with nothing specific to Aspire. If you haven’t written them before, the [Node.js and Express sign-in tutorial](https://learn.microsoft.com/entra/identity-platform/tutorial-v2-nodejs-webapp-msal) walks through them. One thing to watch for: Azure Container Apps terminates TLS in front of your app, so call `app.set("trust proxy", true)`. Otherwise Express builds an `http://` redirect URI, which doesn’t match the `https://` one Aspire registered.

With that in place, the [Express](https://expressjs.com/) version of `/me` looks a lot like the ASP.NET Core one, including sending the user back through sign-in when MSAL can’t get a token silently:

```javascript
const graphBaseUrl = env.ENTRA_WEB_DOWNSTREAM_APIS_MICROSOFT_GRAPH_BASE_URL;
const graphScopes = [env.ENTRA_WEB_DOWNSTREAM_APIS_MICROSOFT_GRAPH_SCOPES_0];

app.get("/me", async (req, res) => {
  try {
    const account = req.session.homeAccountId &&
      await msal.getTokenCache().getAccountByHomeId(req.session.homeAccountId);
    if (!account) {
      return res.redirect("/auth/signin?returnTo=/me");
    }

    const { accessToken } = await msal.acquireTokenSilent({ account, scopes: graphScopes });
    const response = await fetch(`${graphBaseUrl}/me`, { headers: { Authorization: `Bearer ${accessToken}` } });
    if (!response.ok) throw new Error(`Microsoft Graph returned ${response.status}`);

    const { displayName, mail } = await response.json();
    res.json({ displayName, mail });
  } catch (error) {
    if (error instanceof InteractionRequiredAuthError) {
      return res.redirect("/auth/signin?returnTo=/me");
    }
    throw error;
  }
});
```

Run `aspire deploy` again, and the Node.js app gets the same treatment as the ASP.NET Core app: a user-assigned managed identity, a federated identity credential that trusts it, and redirect URIs that point at its container app. Still no secrets.

## Share a tenant with the tenant-scoped resource suffix

App registrations are different from other Azure resources: they don’t live in a resource group. They live in your tenant’s directory. When you and a teammate each run the AppHost, your normal Azure resources end up in separate resource groups, and nobody steps on anyone else. App registrations don’t work that way.

Each app registration has a directory-wide `uniqueName`, which defaults to the Aspire resource name. If you and a teammate both run the AppHost against the same tenant, you’re both updating the same `entra-web` app registration. Your redirect URIs overwrite theirs, your developer certificate replaces theirs, and if you deploy to that same tenant without changing anything, production is in the mix too. Whoever ran the AppHost last wins, and sign-in breaks for everyone else.

The fix is the **tenant-scoped resource suffix**. With the suffix `dev-eric`, the `entra-web` resource creates an app registration named `entra-web-dev-eric`. The Aspire resource name and the environment variable names that your app receives don’t change, so your app code doesn’t care which app registration it’s using.

![Diagram comparing a shared entra-web app registration without a suffix to separate registrations per suffix](https://devblogs.microsoft.com/aspire/wp-content/uploads/sites/90/2026/12/tenant-resource-suffix.webp)

You can set the suffix in a few ways:

- **When you run the AppHost**, enter it in the **Tenant-scoped resource suffix** field of the Azure provisioning dialog, or set the `Azure:TenantResourceSuffix` configuration key. You can change or clear it later with **Change Azure context** in the dashboard.
- **When you run `aspire deploy` interactively**, it prompts for a suffix if `Azure:TenantResourceSuffix` isn’t configured. Set the key, even to an empty string, to skip the prompt. Non-interactive deployments don’t use a suffix unless you configure one.
- **In published Azure templates**, the suffix is a `tenantResourceSuffix` parameter that defaults to an empty string, so your local suffix never ends up in your deployment artifacts.

For example, to set it with the Aspire CLI:

```bash
aspire secret set Azure:TenantResourceSuffix dev-eric
```

Keep in mind that changing the name or the suffix targets a *different* app registration. The old one stays in your tenant until you clean it up. My recommendation is to give every developer their own suffix, use a separate app registration for production (or better yet, a separate tenant for development), and never share an app registration between the two.

## Use an existing app registration

Letting Aspire create app registrations works well when you own the tenant, or at least a development tenant. That isn’t always the case, though. Sometimes you need to use an app registration that already exists:

- Your organization doesn’t let developers create app registrations. A central identity team, or tenant policy, controls who can.
- Your production app registration is managed separately, for example by its own infrastructure-as-code pipeline or a change-control review.
- Other apps already use the app registration, and your app needs to use it too.

For these, use `AddExistingEntraIdApplication`, and pass the **Directory (tenant) ID** and **Application (client) ID** from the app registration’s **Overview** page:

```csharp
var tenantId = builder.AddParameter("entra-tenant-id");
var webClientId = builder.AddParameter("entra-web-client-id");
var webSecret = builder
    .AddParameter("entra-web-secret", secret: true);

var entraWeb = builder.AddExistingEntraIdApplication("entra-web", tenantId, webClientId)
    .WithApiPermissions(EntraIdApi.MicrosoftGraph, EntraIdApiPermission.Delegated("User.Read"))
    .WithClientSecret(webSecret);

builder.AddDotnetProject("web", "../Web/Web.csproj")
    .WithReference(entraWeb);
```

```typescript
const tenantId = await builder.addParameter('entra-tenant-id');
const webClientId = await builder.addParameter('entra-web-client-id');
const webSecret = await builder.addParameter('entra-web-secret', { secret: true });

const entraWeb = await builder.addExistingEntraIdApplication('entra-web', tenantId, webClientId)
    .withExternalApiPermissions(EntraIdWellKnownApi.MicrosoftGraph, [{ name: 'User.Read' }])
    .withClientSecret(webSecret);

await builder.addDotnetProject('web', '../Web/Web.csproj')
    .withReference(entraWeb);
```

Apps that reference an existing app registration receive the same settings as before, so your app code doesn’t change. What changes is that Aspire leaves the app registration alone. It doesn’t create it, look it up, or change it.

The example still needs to call `WithApiPermissions` with `User.Read`. Aspire doesn’t look up the app registration, so it doesn’t know which permissions the app has. `WithApiPermissions` tells it, so the web app gets its `DownstreamApis:MicrosoftGraph` settings.

Because of that, not every method works with an existing app registration. Methods that only describe how your app uses the app registration still work. These include `WithClientSecret`, `WithCertificateFromKeyVault`, `WithApiPermissions`, and `WithFederatedManagedIdentityCredential` for a managed identity trust that you created yourself. Methods that would change the app registration throw an `InvalidOperationException` that tells you what to configure yourself in the [Microsoft Entra admin center](https://entra.microsoft.com):

- `WithRedirectUris`
- `RunWithLocalDeveloperCertificateCredential`
- `PublishWithFederatedManagedIdentityCredential`
- `WithAdminConsent`

That’s why the example above uses a client secret. Aspire can’t register a certificate or create a federated credential on an app registration that it doesn’t own. For deployed apps, you can still avoid the secret by adding the federated credential to the app registration yourself and calling `WithFederatedManagedIdentityCredential` with the managed identity’s client ID. See [Use a managed identity trust that you created](https://aspire.dev/integrations/security/microsoft-entra-id/client-credentials/#use-a-managed-identity-trust-that-you-created) for the values to use.

My suggestion is to let Aspire create app registrations whenever you can, and to use an existing one when you can’t create app registrations in the tenant you deploy to. You can also combine the two. Let Aspire create the app registration during development, where you can try out changes freely. When you’re ready to deploy, make the same changes in your production app registration, then switch the AppHost over with `AsExistingApplication`. At that point, remove calls like `WithRedirectUris`, since Aspire won’t change an app registration that it doesn’t own. For a comparison of `AsExistingApplication` and `AddExistingEntraIdApplication`, see [Existing app registrations](https://aspire.dev/integrations/security/microsoft-entra-id/existing-registrations/).

## Permissions and cleanup

Because app registrations live in your tenant, creating them takes more than Azure permissions. Here are a few things to know before you roll this out to your team:

- The identity that provisions your Azure resources, whether that’s you running locally or your CI pipeline deploying, also creates the app registrations. It needs permission to create app registrations and service principals in the tenant, in addition to deploying to the resource group. Tenant policy can restrict this, in which case an existing app registration is the way to go.
- Some tenants use an app management policy to restrict certificate credentials on app registrations. If yours does, `RunWithLocalDeveloperCertificateCredential` fails, and you’ll need a separate development tenant or a different credential for local runs.
- `WithAdminConsent` grants consent for your whole tenant, so it needs a privileged directory role, such as Cloud Application Administrator for delegated permissions, or Privileged Role Administrator for Microsoft Graph application permissions. Review changes to `WithAdminConsent` and `WithApiPermissions` in pull requests the same way you’d review role assignment changes, and deploy from CI with a dedicated identity that has only the privileges that your AppHost needs.
- Your apps themselves don’t need any of these permissions. They’re only needed by the identity that does the provisioning.

And because app registrations aren’t in a resource group, cleaning up works differently, too:

- **Deleting the resource group doesn’t delete your app registrations.** Aspire’s **Delete Azure resources** command deletes the resource group and then lists the app registrations and service principals that remain, so you can delete them yourself.
- Deleted applications stay soft-deleted for 30 days. Restore or permanently delete one before you deploy again with the same `uniqueName`, or pick a different suffix.
- Removing a call from your AppHost doesn’t always remove what it created in your tenant. For example, a consent grant stays after you remove the last `WithAdminConsent` call for that API.

For the full list, see [Lifecycle and permissions](https://aspire.dev/integrations/security/microsoft-entra-id/lifecycle-and-permissions/).

## Summary

With the Microsoft Entra ID integration, your app registrations live in the AppHost, next to the rest of your app. Aspire creates them, registers your redirect URIs, and sets up credentials without client secrets, both locally and in Azure. It works with apps in any language, and you can still use app registrations that someone else manages.

There’s more that I didn’t cover here, including app roles and exposing your own APIs with scopes. The [Microsoft Entra ID integration docs](https://aspire.dev/integrations/security/microsoft-entra-id/) on aspire.dev cover all of it, including a complete walkthrough of [securing a web app and an API](https://aspire.dev/integrations/security/microsoft-entra-id/secure-web-and-api/).

[Get started with Entra ID in Aspire](https://aspire.dev/integrations/security/microsoft-entra-id/)

Give it a try, and let us know what you think on [GitHub](https://github.com/microsoft/aspire) or [Discord](https://aka.ms/aspire-discord). We’d love to hear how you’re using Entra ID with Aspire, and what’s still getting in your way.
