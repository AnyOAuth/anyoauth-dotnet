# AnyOAuth.SDK

Google and GitHub login for your app. [Quickstart](https://anyoauth.com/docs/) · [Frontend integrations](https://anyoauth.com/docs/frontend-integrations/) · [Custom integration](https://anyoauth.com/docs/custom-integration/)

## Install

.NET 10: `dotnet add reference /absolute/path/to/anyoauth-dotnet/AnyOAuth.SDK.csproj`. Import namespace `AnyOAuth`.

The new helpers are in the updated source; initial published `0.1.0` packages predate them. Registry publication and GitHub source distribution are separate steps.

## Custom backend integration

Register your exact callback and keep credentials on your backend. This SDK exposes the two manual methods; the managed router currently ships in the Node SDK.

### Start login

```csharp
using System;
using System.Text.Json.Nodes;
using AnyOAuth;


// After this call, save loginAttempt in the browser-bound server session, persist it, then redirect to url.
using var client = new Client(Environment.GetEnvironmentVariable("ANYOAUTH_API_ORIGIN") ?? "https://api.anyoauth.com", Environment.GetEnvironmentVariable("ANYOAUTH_CLIENT_ID") ?? "YOUR_CLIENT_ID", Environment.GetEnvironmentVariable("ANYOAUTH_CLIENT_SECRET") ?? "YOUR_CLIENT_SECRET");
var login = await client.StartLogin(new JsonObject { ["provider"] = "google", ["redirectUri"] = Environment.GetEnvironmentVariable("ANYOAUTH_REDIRECT_URI") ?? "https://your-app.example/auth/callback" });
```

Save `loginAttempt` in the initiating browser's server session, persist it, then redirect to `url`.

### Complete login

```csharp
using System;
using System.Text.Json.Nodes;
using AnyOAuth;


// Inside your callback route: session is the initiating browser's server-side session.
// pendingLogin is the loginAttempt you saved before redirecting. Reject a missing session/attempt.
using var client = new Client(Environment.GetEnvironmentVariable("ANYOAUTH_API_ORIGIN") ?? "https://api.anyoauth.com", Environment.GetEnvironmentVariable("ANYOAUTH_CLIENT_ID") ?? "YOUR_CLIENT_ID", Environment.GetEnvironmentVariable("ANYOAUTH_CLIENT_SECRET") ?? "YOUR_CLIENT_SECRET");
var result = await client.CompleteLogin(new JsonObject { ["loginAttempt"] = session["pendingLogin"]!.DeepClone() });
```

Here `session.pendingLogin` (or its language equivalent) is the saved attempt, not a global value. Keep it for `pending`; clear it for terminal results. Only `succeeded` with `profile` creates your application's session. Use `profile.subject` as the user key, rotate your session ID, and destroy that session on logout. Names and emails may be null.

Attempts expire in ten minutes and terminal results are one-time. On an uncertain retrieval failure, start again rather than automatically retrying. [Custom integration guide](https://anyoauth.com/docs/custom-integration/).

## Reference and compatibility

[sdk.json](sdk.json) defines public methods, inputs, outputs and supported managed integrations. [schema.json](schema.json) contains HTTP and SDK models. Field names stay camelCase; methods use the language's normal casing. Existing SDK methods and HTTP payloads remain compatible.

- `StartLogin`
- `CompleteLogin`
- `GetProfile`
- `GetProviders`
- `RevokeProfileToken`
- `CreateLoginAttempt`
- `CreateLoginURL`
- `ValidateLoginCallback`

## Verify

Run `node verify.mjs` with the native toolchain installed. Tests use local fixtures, not production credentials.

License: MIT.

## Source and releases

Repository: https://github.com/AnyOAuth/anyoauth-dotnet

Initial source prerelease: https://github.com/AnyOAuth/anyoauth-dotnet/releases/tag/v0.2.0. See the installation section for availability of the new API. Source is generated in the AnyOAuth monorepo; propose changes there so every language stays aligned. Registry publication and GitHub distribution are separate release steps.
