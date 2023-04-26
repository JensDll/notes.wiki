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
    &state=CfDJ8OypQUa7rIxNuB4u50A__Ny8MX6ZzzjMauKgAo7WfmLY6abTxX9js3CFxEJXedMIPK7tOzZmQVEnDjDty-4ew5v-bHf3tb-FTeQCAcz-YE8r4R27zlNqpUa4pchxMrXY91pdILZzctBFShx0waquMJb8SiNCYXSP8qs60cKuw738He6Xwzn0iChgw4FxbP2wz5Jg4mypHVsjlkudDEyzBmzF3BnStiiPo3z3de8tq0PUDB6Y0Rq4j4P0nkUgmMHuuFNGfseb59w6AypG6c-xV-epzwPlM8Zjd0povIW11vHHVnCTjUZZUp8xiHcU3hz98ObNqyEdcK4ZzwjqxNkIDl-G2cU5HwSxsxNXQtR72IKvCkiAO7ZhYcJ4vKcSXwzi4g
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
       %26state%3DCfDJ8OypQUa7rIxNuB4u50A__Ny8MX6ZzzjMauKgAo7WfmLY6abTxX9js3CFxEJXedMIPK7tOzZmQVEnDjDty-4ew5v-bHf3tb-FTeQCAcz-YE8r4R27zlNqpUa4pchxMrXY91pdILZzctBFShx0waquMJb8SiNCYXSP8qs60cKuw738He6Xwzn0iChgw4FxbP2wz5Jg4mypHVsjlkudDEyzBmzF3BnStiiPo3z3de8tq0PUDB6Y0Rq4j4P0nkUgmMHuuFNGfseb59w6AypG6c-xV-epzwPlM8Zjd0povIW11vHHVnCTjUZZUp8xiHcU3hz98ObNqyEdcK4ZzwjqxNkIDl-G2cU5HwSxsxNXQtR72IKvCkiAO7ZhYcJ4vKcSXwzi4g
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
  [PKCE](https://www.rfc-editor.org/rfc/rfc7636)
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
    &state=CfDJ8OypQUa7rIxNuB4u50A__NxJoPEWComABLtXRzE8oHK4L5PLI5d_O9I4J0PARXS8GRi2W_4QPCLeqIsaWRvVmhq3a118l2BjsDRtpBvqTePVGU4o8aF7f_XTojWwL5ZVbC0YIaIYyJYfuOdy738VnXkP_uJ4qnH4frpdUqIdKrzXMhd4YPFtNXCcwhfMlCL2KCEshhYxKtFfqEk1f8e5FD1Ax26Fqz21ERSYiyLkVffFXBVGog5LEcq4JNpBrC8atD_WbntugcqLhA7WqZ5uKeWag0SiWNz6BI3pOuEVxDCAHs-oAFp_oOJGk1BWRF9CFMhyWFKXYPvCk8Ls3hP2SmuvQiyQBi4LAxbbVidVcgWWDjOvaBTWvehWX-3tClhQ8Q
    &session_state=stBZsjn19D-NG9aXXsnQfuK7u86xOSaeZBeq_0WzVDg.35463F3A01E82B3F7B29E61C3666C1A5
    &iss=https%3A%2F%2Flocalhost%3A5000
set-cookie: ConsentResponse.RHeRAj6umHoc2VOZ2XqjeITgctjAzfP_MQIuaJWh7Po=.; expires=Fri, 31 Dec 1999 23:00:00 GMT; path=/; secure; httponly
set-cookie: idsrv=CfDJ8OypQUa7rIxNuB4u50A__Nxrcv-RV...; path=/; secure; samesite=none; httponly
```

```text
GET https://localhost:5010/signin-bff...
```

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
