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
* RIDSER_PROXY_TARGET_RULE_tttttt
* RIDSER_PROXY_TARGET
* RIDSER_REDIS_URL
* RIDSER_SESSION_COOKIE_NAME
* RIDSER_SESSION_COOKIE_PATH
* RIDSER_SESSION_SECRET
* RIDSER_SESSION_REFRESH_THRESHOLD
