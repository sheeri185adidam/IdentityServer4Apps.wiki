## Definitions
   ### resource owner
      The resource owner is the user who authorizes an application to access their account. 
      The application’s access to the user’s account is limited to the “scope” of the 
      authorization granted (e.g. read or write access).

    (RFC definition): An entity capable of granting access to a protected resource.
      When the resource owner is a person, it is referred to as an
      end-user.


   ### resource server
      The server hosting the protected resources, capable of accepting
      and responding to protected resource requests using access tokens.

   ### client
      An application making protected resource requests on behalf of the
      resource owner and with its authorization.  The term "client" does
      not imply any particular implementation characteristics (e.g.,
      whether the application executes on a server, a desktop, or other
      devices).

   ### authorization server
      The server issuing access tokens to the client after successfully
      authenticating the resource owner and obtaining authorization.

## Token Types
### Access Token
    Access tokens are credentials used to access protected resources.

### Refresh Token 
    Refresh tokens are credentials used to request an access token from the _Authorization Server_ when 
    the access token in invalid or expires or or to obtain additional access tokens with identical or narrower scope.

### JWT (JSON Web Tokens)
    Even though an implementation of Authorization Server can use any format for tokens. 
    JWT are widely used format for tokens. They are self-contained meaning tokens can be validated and verified
    without any interaction with outside source.

## OAuth2 Flow
     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |     Owner     |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+

     The abstract OAuth 2.0 flow illustrated in Figure 1 describes the
     interaction between the four roles and includes the following steps:

     (A)  The client requests authorization from the resource owner.  The
          authorization request can be made directly to the resource owner
          (as shown), or preferably indirectly via the authorization
          server as an intermediary.
  
     (B)  The client receives an authorization grant, which is a
          credential representing the resource owner's authorization,
          expressed using one of four grant types defined in this
          specification or using an extension grant type.  The
          authorization grant type depends on the method used by the
          client to request authorization and the types supported by the
          authorization server.

     (C)  The client requests an access token by authenticating with the
          authorization server and presenting the authorization grant.

     (D)  The authorization server authenticates the client and validates
          the authorization grant, and if valid, issues an access token.

     (E)  The client requests the protected resource from the resource
          server and authenticates by presenting the access token.
  
     (F)  The resource server validates the access token, and if valid,
        serves the request.

## Authorization Grant Types
### Authorization Code
    The client redirects the _Resource Owner_ to the _Authorization Server_ to authenticate itself. 
    The _Authorization     Server_  post authentication of the _Resource Owner_ redirects the _Resource Owner_ 
    back to the client with the authentication code. The benefit of this method is that the credentials 
    used by _Resource Owner_ to authenticate live at     _Resource Owner_ instead of client and the 
    authentication code is sent directly back to the client.

    Less-trusted(third party) apps have to use this method of authorization

### Implicit
    This is similar to authorization code flow described above except in this case, the client is 
    issued an access token by the _Authorization Server_ instead of being issued 
    an authorization code(which would have later been used to get access token).

    SPAs(Single-page javascript web-Applications) support this type of authorization.

### Resource Owner Password Credentials
    The client uses resource owner credentials(i.e. username and password) as an authorization grant 
    in order to get an access token from the _Authorization Server_

    Highly-trusted(first party) apps have to use this method of authorization.

### Client Credentials
    The client uses its own credentials(i.e. username and password) as an authorization grant in order 
    to get an access token from the _Authorization Server_

    Non-Interactive applications like webapps/server apps that don't require user interaction support this
    type of authorization.

## Access and Refresh Token Workflow
      +--------+                                           +---------------+
      |        |--(A)------- Authorization Grant --------->|               |
      |        |                                           |               |
      |        |<-(B)----------- Access Token -------------|               |
      |        |               & Refresh Token             |               |
      |        |                                           |               |
      |        |                            +----------+   |               |
      |        |--(C)---- Access Token ---->|          |   |               |
      |        |                            |          |   |               |
      |        |<-(D)- Protected Resource --| Resource |   | Authorization |
      | Client |                            |  Server  |   |     Server    |
      |        |--(E)---- Access Token ---->|          |   |               |
      |        |                            |          |   |               |
      |        |<-(F)- Invalid Token Error -|          |   |               |
      |        |                            +----------+   |               |
      |        |                                           |               |
      |        |--(G)----------- Refresh Token ----------->|               |
      |        |                                           |               |
      |        |<-(H)----------- Access Token -------------|               |
      +--------+           & Optional Refresh Token        +---------------+

## Client Types
### confidential
    Clients which maintain their credentials like clients implemented on a secure server with restricted access
    credentials.

### public
    Clients which can't maintain client credentials securely like web-browser based application

## Client Authentication
### Client Password
    In this authentication, the _Authentication Server_ requires client to send client_id 
    and client_secret 
    **client_id**: The client identifier that _Authentication Server_ knows to
    identify the client 
    **client_secret**: The client secret that is known to the _Authentication Server_ too to verify the client
    
    The authorization server MUST support the HTTP Basic authentication scheme for authenticating 
    clients that were issued a client password.

## Endpoints
    Authorization Endpoint:
    Used by client to obtain authorization from the resource owner.
 
    Token Endpoint:
    Used by client to obtain access token.

    Client Endpoint:
    Used by authorization server to redirect the authorization code to the client.

## Workflows
### Authorization Code Grant
