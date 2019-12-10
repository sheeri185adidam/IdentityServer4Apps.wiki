IdentityServer is a Authentication/Token provider that implements OpenID Connect and OAuth2 protocols.

## Discovery Endpoint
IdentityServer exposes a discovery endpoint to let the clients know of the various endpoints to use to talk to the identity server. The discovery endpoint is exposed at **/.well-known/openid-configuration**
We can use [IdentityModel](https://github.com/IdentityModel/IdentityModel) library to programmatically access the discovery endpoint.


