Configuration options are at first loaded from the file `.env`. The file may be missing, then this step is skipped.

A sample `.env` file may look like this:

```text
RIDSER_BIND_PORT=3000
RIDSER_BIND_ADDRESS="::"
RUST_LOG=ridser=trace
```

Afterwards the environment variables are read to configure the behavior of the application.

These options are available:

* RIDSER_BIND_PORT
* RIDSER_BIND_ADDRESS
* RIDSER_OIDC_ISSUER_URL
* RIDSER_OIDC_CLIENT_ID
* RIDSER_OIDC_CLIENT_SECRET
* RIDSER_OIDC_AUTH_URL
* RIDSER_LOGIN_REDIRECT_APP_URIS
* RIDSER_LOGOUT_REDIRECT_APP_URIS
* RIDSER_LOGOUT_SSO_URI
* RIDSER_PROXY_TARGET
* RIDSER_PROXY_TARGET_RULE_tttttt
* RIDSER_REDIS_URL
* RIDSER_SESSION_COOKIE_NAME
* RIDSER_SESSION_COOKIE_PATH
* RIDSER_SESSION_SECRET
* RIDSER_SESSION_REFRESH_THRESHOLD

## RIDSER_BIND_PORT

Set the listening network port for the application. The default value is `3000`.


## RIDSER_BIND_ADDRESS

Set the listening address for the application. The default value is `::` which means all IPv4 and IPv6 interfaces.


## RIDSER_OIDC_ISSUER_URL

*(Required)*
Set the token issuer URL. The URL is used to discover the OpenID connect endpoints and token signing key.


## RIDSER_OIDC_CLIENT_ID

*(Required)*
Sets the client identifier for the application used for the authorization code flow.


## RIDSER_OIDC_CLIENT_SECRET

*(Required)*
Sets the client secret for the application used for the authorization code flow.


## RIDSER_OIDC_AUTH_URL

Optionally override the authorization endpoint if the user facing URL differs from the URL auto discovery.


## RIDSER_LOGIN_REDIRECT_APP_URIS

*(Required)*
A list of allowed URLs to redirect the user to after logging in.

Each item may end in an asterisk to indicate any value is allowed there.

The list items are separated by a comma (without any space).

Example value: `http://localhost:4800/app/auth/*,http://localhost:3000/app/main`


## RIDSER_LOGOUT_REDIRECT_APP_URIS

*(Required)*
A list of allowed URLs to redirect the user to after logout.

The list items are separated by a comma (without any space).

Example value: `http://localhost:4800/,http://localhost:3000/app/logout`


## RIDSER_LOGOUT_SSO_URI

*(Required)*
The user facing logout URL of the OIDC provider.

Example value: `http://localhost:8101/realms/multcorp/protocol/openid-connect/logout`


## RIDSER_PROXY_TARGET

*(Required)*
The default target for proxied requests. Every request to `/api` is proxied to this target.

Example value: `http://protected-service:8000/api`


## RIDSER_PROXY_TARGET_RULE_tttttt

Additional targets for proxying requests.
Every variable with the prefix `RIDSER_PROXY_TARGET_RULE_` is evaluated.
To create multiple rewrites, create a separate rule name for each.

The value must be in the form of `<PREFIX>=><PROXY-TARGET-BASE-URL>`.

Example value: `/subroute/=>http://second-service:6000/sub/api/`


## RIDSER_REDIS_URL

*(Required)*
The URL of the redis cache.

Example value: `redis://local-redis:6739`


## RIDSER_SESSION_COOKIE_NAME

The name of the cookie to store session information. Default value is `ridser.sid`.


## RIDSER_SESSION_COOKIE_PATH

The path of the cookie to store session information.
Can be used to restrict the cookie to a specific path.
Default value is `/`.


## RIDSER_SESSION_SECRET

*(Required)*
A server side secret used to protect session information.
Must be at least 64 characters long.


## RIDSER_SESSION_REFRESH_THRESHOLD

*(Required)*
A token refresh must be triggered from the front-end.
A refresh is denied if the token is valid for more than this number of seconds.

Example value: `10`

