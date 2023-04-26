# Identity Server

## Login

```text
GET https://localhost:5010/bff/login
```

```text
HTTP 302 Found
location: https://localhost:5000/connect/authorize
    ?client_id=bff
    &redirect_uri=https%3A%2F%2Flocalhost%3A5010%2Fsignin-bff
    &response_type=code
    &scope=openid%20profile%20offline_access%20session.read
    &code_challenge=C70BcyZ82C2lcQ2gT40-2K5S7cQ5DF4Ygi5XilXrabQ
    &code_challenge_method=S256
    &nonce=638181060396063249.ODY2NjFhNTYtYzM0MC00MGRjLThkZDktYzQ3MDIwY2M3YzdjZjBiOWQxNTktZjEyOC00OTg1LWE3NjYtNmU3NDBjOTkyZGMz
    &state=CfDJ8OypQUa7rIxNuB4u50A__NxOrsJeuNNuDbKbHSIC6s8HwP6EH4zard...
    &x-client-SKU=ID_NETSTANDARD2_0
    &x-client-ver=6.15.1.0
```

```text
GET https://localhost:5000/connect/authorize...
```

- There is not yet any identity server cookie set [`user` is `null`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/AuthorizeEndpoint.cs#L62)

```text
HTTP 302 Found
location: https://localhost:5000/login
   ?ReturnUrl=%2Fconnect%2Fauthorize%2Fcallback
       %3Fclient_id%3Dbff
       %26redirect_uri%3Dhttps%253A%252F%252Flocalhost%253A5010%252Fsignin-bff
       %26response_type%3Dcode
       %26scope%3Dopenid%2520profile%2520offline_access%2520session.read
       %26code_challenge%3DC70BcyZ82C2lcQ2gT40-2K5S7cQ5DF4Ygi5XilXrabQ
       %26code_challenge_method%3DS256%26nonce%3D638181060396063249.ODY2NjFhNTYtYzM0MC00MGRjLThkZDktYzQ3MDIwY2M3YzdjZjBiOWQxNTktZjEyOC00OTg1LWE3NjYtNmU3NDBjOTkyZGMz
       %26state%3DCfDJ8OypQUa7rIxNuB4u50A__NxOrsJeuNNuDbKbHSIC6s8HwP6EH4zard...
       %26x-client-SKU%3DID_NETSTANDARD2_0
       %26x-client-ver%3D6.15.1.0
```

```text
GET https://localhost:5000/login?ReturnUrl=...
```

> The login page gets displayed

1. Collect user information
2. 2FA
3. The login button is pressed

```text
POST https://localhost:5000/login?ReturnUrl=<ReturnUrl>
```

```text
HTTP 302 Found
location: <ReturnUrl>
set-cookie: idsrv.session=F15DEF7DD63B6DE6396E1FEBCAC2BBAC; path=/; secure; samesite=strict
set-cookie: idsrv=CfDJ8OypQUa7rIxNuB4u50A__Nx6WQF0h...; path=/; secure; samesite=none; httponly
```

```text
GET <ReturnUrl>
```

- The identity server cookies are now set
  [`user` is `ClaimsPrincipal`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/AuthorizeCallbackEndpoint.cs#L48).
  When calling `httpContext.SignInAsync` the `IdentityServerAuthenticationService` automatically adds the `idsrv.session`
  cookie to the response, if it doesn't exist. See
  [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Hosting/IdentityServerAuthenticationService.cs#L59)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Services/Default/DefaultUserSession.cs#L190)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Services/Default/DefaultUserSession.cs#L286)
- The [`ValidatedAuthorizeRequest`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Validation/Models/ValidatedAuthorizeRequest.cs)
  is
  [persisted](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/AuthorizeEndpointBase.cs#L138)
  to storage through the
  [`AuthorizeResponseGenerator`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/ResponseHandling/Default/AuthorizeResponseGenerator.cs#L95).
  It uses the
  [`DefaultAuthorizationCodeStore`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Stores/Default/DefaultAuthorizationCodeStore.cs#L40)
  which in turn depends on the user provided
  [`IPersistedGrantStore`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/Storage/Stores/IPersistedGrantStore.cs).
  The
  [`DefaultAuthorizationCodeStore`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Stores/Default/DefaultAuthorizationCodeStore.cs)
  is, for example, used by the
  [`TokenRequestValidator`](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Validation/Default/TokenRequestValidator.cs#L254)
  to implement
  [PKCE](https://www.rfc-editor.org/rfc/rfc7636). See in particular [section 4.4](https://www.rfc-editor.org/rfc/rfc7636#section-4.4)
- The `code` query parameter in the response points to the persisted `ValidatedAuthorizeRequest`
  in storage. It is added to the response
  [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/AuthorizeEndpointBase.cs#L144)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/Results/AuthorizeResult.cs#L28)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/Results/AuthorizeResult.cs#L72)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/Results/AuthorizeResult.cs#L109)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/Results/AuthorizeResult.cs#L118)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/Results/AuthorizeResult.cs#L147)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Extensions/AuthorizeResponseExtensions.cs#L33).
  It is generated
  [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Endpoints/AuthorizeEndpointBase.cs#L138)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/ResponseHandling/Default/AuthorizeResponseGenerator.cs#L101)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/ResponseHandling/Default/AuthorizeResponseGenerator.cs#L144)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Stores/Default/DefaultAuthorizationCodeStore.cs#L44)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Stores/Default/DefaultGrantStore.cs#L172)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Stores/Default/DefaultGrantStore.cs#L82)
  :arrow_right: [here](https://github.com/DuendeSoftware/IdentityServer/blob/6.2.3/src/IdentityServer/Services/Default/DefaultHandleGenerationService.cs#L23)

```text
HTTP 302 Found
location: https://localhost:5010/signin-bff
    ?code=F0D412D957BC43E86A654875878E6AF59A4A2928653686CABCF65B5C390E8C89-1
    &scope=openid%20profile%20offline_access%20session.read
    &state=CfDJ8OypQUa7rIxNuB4u50A__NxOrsJeuNNuDbKbHSIC6s8HwP6EH4zard...
    &session_state=dTNBzYl7jmjCRQTdJDmh4-S1PIhEvqpLFWmzhordGiw.22F134F3DF7218A0D5271DBC4C4A37D6
    &iss=https%3A%2F%2Flocalhost%3A5000
set-cookie: ConsentResponse.RHeRAj6umHoc2VOZ2XqjeITgctjAzfP_MQIuaJWh7Po=.; expires=Fri, 31 Dec 1999 23:00:00 GMT; path=/; secure; httponly
set-cookie: idsrv=CfDJ8OypQUa7rIxNuB4u50A__Nxrcv-RV...; path=/; secure; samesite=none; httponly
```

```text
GET https://localhost:5010/signin-bff...
```

- The by [Data Protection APIs](https://learn.microsoft.com/en-gb/aspnet/core/security/data-protection/using-data-protection?view=aspnetcore-7.0)
  protected state parameter includes the roundtripped `code_verifier` value for PKCE.
  It is read from the authorization response [here](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/OpenIdConnect/src/OpenIdConnectHandler.cs#L556)
- The `ClaimsPrinciple` used to
  [sign-in](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/Core/src/RemoteAuthenticationHandler.cs#L162)
  `__Host-bff` is read from the ID Token
  [here](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/OpenIdConnect/src/OpenIdConnectHandler.cs#L706)
  :arrow_right: [here](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/OpenIdConnect/src/OpenIdConnectHandler.cs#L1248).
  `Options.SecurityTokenValidator` is
  [`JwtSecurityTokenHandler`](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/v6.26.1/src/System.IdentityModel.Tokens.Jwt/JwtSecurityTokenHandler.cs#L835).
  Alternatively, it can be retrieved from the user info endpoint
  [here](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/OpenIdConnect/src/OpenIdConnectHandler.cs#L759)
  :arrow_right: [here](https://github.com/dotnet/aspnetcore/blob/v7.0.5/src/Security/Authentication/OpenIdConnect/src/OpenIdConnectHandler.cs#L884)

```text
HTTP 302 Found
location: /
set-cookie: .AspNetCore.Correlation.JZk9DJqgVq5UWVcLySwPcthxAN8EdSJgrsQrJPUaj2k=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/signin-bff; secure; samesite=none; httponly
set-cookie: .AspNetCore.OpenIdConnect.Nonce.CfDJ8OypQUa7rIxNuB4u50A__NyyW6JBATo4...; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/signin-bff; secure; samesite=none; httponly
set-cookie: __Host-bff=CfDJ8OypQUa7rIxNuB4u50A__NyK3mNWE; path=/; secure; samesite=strict; httponly
```

> The home page gets displayed

The user is authenticated through the `__Host-bff` cookie on the `bff` client.

## URL Encoding

| Encoded | Decoded |
| --- | --- |
| `%3A` | `:` |
| `%2F` | `/` | <!-- markdownlint-disable-next-line MD038 -->
| `%20` | ` ` |
| `%3D` | `=` |
| `%3F` | `?` |
| `%26` | `&` |
| `%25` | `%` |
