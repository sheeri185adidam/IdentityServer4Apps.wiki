OpenID Connect is an authentication layer(also called identity layer) on top of OAuth2.0 to provide mechanisms for clients to authenticate while accessing authorization endpoint of an Authorization Server.

## Workflow
    +--------+                                   +--------+
    |        |                                   |        |
    |        |---------(1) AuthN Request-------->|        |
    |        |                                   |        |
    |        |  +--------+                       |        |
    |        |  |        |                       |        |
    |        |  |  End-  |<--(2) AuthN & AuthZ-->|        |
    |        |  |  User  |                       |        |
    |   RP   |  |        |                       |   OP   |
    |        |  +--------+                       |        |
    |        |                                   |        |
    |        |<--------(3) AuthN Response--------|        |
    |        |                                   |        |
    |        |---------(4) UserInfo Request----->|        |
    |        |                                   |        |
    |        |<--------(5) UserInfo Response-----|        |
    |        |                                   |        |
    +--------+                                   +--------+

    1. The client sends a request to the OpenID Provider(also called Authorization Server in OAuth2) OP
    2. The OP authenticates the End-User and obtains authorization.
    3. The OP responds with an ID(Identity) Token and usually an Access Token.
    4. The client can send a request with the Access Token to the UserInfo Endpoint.
    5. The UserInfo Endpoint returns Claims about the End-User.

## ID Token
    Identity(ID) Token is represented as JSON Web Token(JWT)

## Authentication
    The OpenID Connect provider authenticates end user and returns upon success an
    identity token, which the end user relies on. The Identity Token contains a list of Claims.

    Authentication can be achieved in three ways:
      1. Authorization Code Flow
      2. Implicit Flow
      3. Hybrid Flow

## Workflows
### Authorization Code Flow
    The Authorization Code Flow goes through the following steps:

    1. Client prepares an Authentication Request containing the desired request parameters.
    2. Client sends the request to the Authorization Server.
    3. Authorization Server Authenticates the End-User.
    4. Authorization Server obtains End-User Consent/Authorization.
    5. Authorization Server sends the End-User back to the Client with an Authorization Code.
    6. Client requests a response using the Authorization Code at the Token Endpoint.
    7. Client receives a response that contains an ID Token and Access Token in the response body.
    8. Client validates the ID token and retrieves the End-User's Subject Identifier.

