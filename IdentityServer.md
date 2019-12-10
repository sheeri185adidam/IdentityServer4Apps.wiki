IdentityServer is a Authentication/Token provider that implements OpenID Connect and OAuth2 protocols.

## Discovery Endpoint
IdentityServer exposes a discovery endpoint to let the clients know of the various endpoints to use to talk to the identity server. For example, generally if IdentityServer is running locally at port 5000, the discovery endpoint is exposed at http://localhost:5000/.well-known/openid-configuration
The discovery endpoint exposes following information:


