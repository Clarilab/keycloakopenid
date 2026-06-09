# Keycloak Authentication Plugin

This Keycloak authentication plugin is a middleware for Go applications, which manages user authentication using Keycloak, an open-source identity and access management solution.

## Code Explanation

### Structs

The plugin uses several data structures:

- Config: This struct stores the configuration details of the Keycloak instance, such as the URL, client ID, and client secret.
  keycloakAuth: This struct is the main component of the plugin, storing the next HTTP handler and the configuration.
  KeycloakTokenResponse: This struct stores the response from Keycloak when a token is requested.
- state: This struct stores the URL to which the user should be redirected after successful authentication.

### Main Functions

The plugin has several main functions:

- CreateConfig(): Initializes and returns a new Config struct.
- New(): Creates a new Keycloak authentication middleware. It checks the provided configuration and returns an error if the Keycloak URL or client ID is not provided.
- ServeHTTP(): This is the main function of the middleware. It checks for an "Authorization" cookie in the request. If the cookie exists and its value starts with "Bearer ", it verifies the token. If the token is valid, it allows the request to proceed. If the token is invalid, it redirects the request to Keycloak for authentication. If the cookie does not exist, it checks for an authorization code in the request URL. If the code exists, it exchanges it for a token. If the code does not exist, it redirects the request to Keycloak for authentication.
- exchangeAuthCode(): Exchanges an authorization code for a token.
- redirectToKeycloak(): Redirects the request to Keycloak for authentication.
- verifyToken(): Verifies the validity of a token.

## How it Works

When a request is received, the middleware first checks for an "Authorization" cookie. If it exists and the token inside is valid, the request is allowed to proceed.
If the token is invalid or doesn't exist, the middleware checks for an authorization code in the request URL.
If the authorization code exists, the middleware exchanges it for a token, sets this token as a cookie, and redirects the user to their original location.
If the authorization code doesn't exist, the middleware redirects the user to Keycloak for authentication.
The user is then prompted to enter their credentials on the Keycloak login page. After successful authentication, Keycloak redirects the user back to the application with an authorization code.
The middleware then exchanges this code for a token and the process starts over.
By using this middleware, applications can easily integrate with Keycloak for user authentication without having to implement the logic themselves.

## Installation

First, enable the plugins support in your Traefik configuration file (traefik.yml or traefik.toml):

```yaml
experimental:
  plugins:
    keycloakopenid:
      moduleName: "github.com/Clarilab/keycloakopenid"
      version: "v0.1.0"
```

Usage
Add the plugin's specific configuration to your Traefik routers:

```yaml
http:
  middlewares:
    my-keycloakopenid:
      plugin:
        keycloakopenid:
          KeycloakURL: "my-keycloak-url.com" # <- Also supports complete URL, e.g. https://my-keycloak-url.com/auth
          ClientID: "<CLIENT_ID"
          ClientSecret: "<CLIENT_SECRET"
          KeycloakRealm: "<REALM"
          Scope: "<Scope [space delimited] (default: 'openid', example: 'openid profile email')"
          TokenCookieName: "<TOKEN_COOKIE_NAME (default: 'AUTH_TOKEN')"
          UseAuthHeader: "<true|false (default: false)"
          IgnorePathPrefixes: "/api,/favicon.ico [comma delimited] (optional)"
          Audience: "<AUDIENCE (default: ClientID, required for Keycloak 26.6.2+)"
```

Alternatively, ClientID and ClientSecret can be read from a file to support Docker Secrets and Kubernetes Secrets:

```yaml
http:
  middlewares:
    my-keycloakopenid:
      plugin:
        keycloakopenid:
          KeycloakURL: "https://my-keycloak-url.com/auth"
          ClientIDFile: "/run/secrets/clientId.txt"
          ClientSecretFile: "/run/secrets/clientSecret.txt"
          KeycloakRealm: "<REALM"
          Scope: "<SCOPE [space delimited] (default: 'openid', example: 'openid profile email')"
          TokenCookieName: "<TOKEN_COOKIE_NAME (default: 'AUTH_TOKEN')"
          UseAuthHeader: "<true|false (default: false)"
```

Last but not least, each configuration can be read from environment file to support some Kubernetes configurations:

```yaml
http:
  middlewares:
    my-keycloakopenid:
      plugin:
        keycloakopenid:
          KeycloakURLEnv: "MY_KEYCLOAK_URL"
          ClientIDEnv: "MY_KEYCLOAK_CLIENT_ID"
          ClientSecretEnv: "MY_KEYCLOAK_CLIENT_SECRET"
          KeycloakRealmEnv: "MY_KEYCLOAK_REALM"
          ScopeEnv: "SCOPE [space delimited] (default: 'openid', example: 'openid profile email')"
          TokenCookieNameEnv: "TOKEN_COOKIE_NAME (default: 'AUTH_TOKEN')"
          UseAuthHeaderEnv: "USE_AUTH_HEADER (default: false)"
```

This plugin also sets a header with a claim from Keycloak, as it has become reasonably common. Claim name and header name can be modified.  
The default claim is <code>preferred_username</code>, the default header name is <code>X-Forwarded-User</code> :

```yaml
http:
  middlewares:
    my-keycloakopenid:
      plugin:
        keycloakopenid:
          KeycloakURL: "my-keycloak-url.com" # <- Also supports complete URL, e.g. https://my-keycloak-url.com/auth
          ClientID: "<CLIENT_ID"
          ClientSecret: "<CLIENT_SECRET"
          KeycloakRealm: "<REALM"
          Scope: "<SCOPE [space delimited] (default: 'openid', example: 'openid profile email')"
          TokenCookieName: "TOKEN_COOKIE_NAME (default: "AUTH_TOKEN)"
          UseAuthHeader: "true|false (default: false)"
          UserClaimName: "my-uncommon-claim"
          UserHeaderName: "X-Custom-Header"
```

This plugin additionally provides the option to define a condition based on a regular expression applied to a claim.

If the condition is not met, the request will be denied with a 403 status code and the message "insufficient permissions", instead of granting access to the website.

```yaml
http:
  middlewares:
    my-keycloakopenid:
      plugin:
        keycloakopenid:
          KeycloakURL: "my-keycloak-url.com" # <- Also supports complete URL, e.g. https://my-keycloak-url.com/auth
          ClientID: "<CLIENT_ID"
          ClientSecret: "<CLIENT_SECRET"
          KeycloakRealm: "<REALM"
          Scope: "<SCOPE [space delimited] (default: 'openid', example: 'openid profile email')"
          TokenCookieName: "TOKEN_COOKIE_NAME (default: "AUTH_TOKEN)"
          ConditionalAccessClaim: "groups"
          ConditionalAccessRegexp: ".*(?:/admin).*"
```

## Keycloak 26.6.2+ Compatibility

Starting with Keycloak 26.6.2, the token introspection endpoint validates that the authenticated client is present in the token's `aud` (audience) claim. If not, introspection returns `{"active": false}` and all authenticated requests will fail.

To ensure compatibility:
1. Set the `Audience` config field to match your Keycloak client's expected audience value
2. In Keycloak, configure an **Audience protocol mapper** on the client that issues tokens to include your introspecting client's `client_id` in the token's `aud` claim

The default value for `Audience` is your `ClientID`. If you have a custom audience configured in Keycloak, set it explicitly.

## Special thanks

Special thanks to the original project [Gwojda/keycloakopenid](https://github.com/Gwojda/keycloakopenid) for providing the foundation on which this plugin was built.
