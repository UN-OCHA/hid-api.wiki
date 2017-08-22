As mentioned [here](https://github.com/UN-OCHA/hid_api/wiki/Quickstart-on-how-to-integrate-with-HID-Auth), authentication of a client application with Humanitarian ID can be done via JSON Web Tokens or OAuth 2 / OpenID Connect. This page looks in details into the integration via the OAuth 2 / OpenID Connect, which is currently the most widely used method.

# Web Standards

Humanitarian ID’s authentication service is built on [OpenID Connect 1.0](http://openid.net/connect/), an identity standard that layers on top of [OAuth 2](http://oauth.net/2/). If you are new to OpenID Connect or SSO integrations, the [OpenID Connect FAQ](http://openid.net/connect/faq/) is helpful.

# Simple Authentication Process

This process relies on the [OAuth Implicit Flow](http://openid.net/specs/openid-connect-implicit-1_0.html), a mechanism to grant access to users that minimizes exposure of secret keys. This is the preferred method for Javascript-based, browser-side applications where the request details for authentication might be exposed.
This interaction facilitates logging a user into Humanitarian ID and identifying that user to your application for local authentication.

[[images/simple_auth_process.png]]

## Request (https://auth.humanitarian.id/oauth/authorize)

You will begin the Authorization process by redirecting the user to the OAuth Authorization API with appropriate parameters.
Let's walk through the process with an imaginary, previously registered application with the Client ID `your-app-1`.
Issue an API Call to authorize the user with the following parameters:

 * **client_id**: The unique Client ID, in our example this is `your-app-1`.
 * **redirect_uri**: The redirect URI registered to your application. For a web application this should be an absolute URL. For a device application you will probably need to create a custom protocol handler, resulting in something like `yourapp://authorized`.
 * **response_type**: This is the parameter that instructs Humanitarian ID which authentication process you want to use. Specify “token” for the “Simple/Implicit” authentication process.
 * **state**: A random value generated for the request your application will receive in the response. Ensure this value matches before trusting the server response to avoid [vulnerability to CSRF attacks](http://www.twobotechnologies.com/blog/2014/02/importance-of-state-in-oauth2.html).

### Universal parameters

This parameter should be included with all requests. Even though we currently require a specific value for each of them, forwards compatibility with the evolution of Humanitarian ID requires these to be explicitly set in your client application.

 * **scope**: The specific set of access permissions being requested of the authentication service. This value should be specified as “profile”. In the future alternate scopes might be provided for different permissions to other services.

### Example Request
 * Website Authentication Request: https://auth.humanitarian.id/oauth/authorize?response_type=token&client_id=your-app-1&scope=profile&redirect_uri=https://yourapp.example.com/oauthenticate&state=12345
 * Native Application Authentication Request: https://auth.humanitarian.id/oauth/authorize?response_type=token&client_id=your-app-1&scope=profile&redirect_uri=yourapp://authorized&state=12345

## Response

The service will verify your application and redirect the user to the next step, which might vary depending on the user’s status or whether the application has been used by this user before:

 * if the user is not currently logged into Humanitarian ID, they will be prompted to login on the Humanitarian ID site. If another application sends the user to HID to login, an existing session will be leveraged in lieu of requiring login credentials again.
 * if the user has never logged in with the client application before, they will be prompted to authorize the application to access their Humanitarian ID account.

Once these two steps are completed the user is redirected back to the original application, to the redirect_uri specified in the initial request. See the [guide for details on the request back to the client](http://openid.net/specs/openid-connect-implicit-1_0.html#ImplicitResponse).

# Extra Secure Authentication Process

The “Extra Secure” authentication process uses the “Basic Flow” as described by OpenID Connect, which is built on the Auth grant flow in OAuth. This is the preferred authentication mechanism for server-based applications as it has an extra degree of security in the form of short-lived access tokens and the use of the client secret and JWT-encoded ID token that allows your application to actively check that the authentication being granted is correct and current for each interaction. See the [Basic Flow Guide](http://openid.net/specs/openid-connect-basic-1_0.html) for details on integrating as an OAuth consumer.