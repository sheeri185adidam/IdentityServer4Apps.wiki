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