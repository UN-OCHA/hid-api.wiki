As mentioned [here](https://github.com/UN-OCHA/hid_api/wiki/Quickstart-on-how-to-integrate-with-HID-Auth), authentication of a client application with Humanitarian ID can be done via JSON Web Tokens or OAuth 2 / OpenID Connect. This page looks in details into the integration via the OAuth 2 / OpenID Connect, which is currently the most widely used method.

# Web Standards

Humanitarian ID’s authentication service is built on [OpenID Connect 1.0](http://openid.net/connect/), an identity standard that layers on top of [OAuth 2](http://oauth.net/2/). If you are new to OpenID Connect or SSO integrations, the [OpenID Connect FAQ](http://openid.net/connect/faq/) is helpful.

# Simple Authentication Process

This process relies on the [OAuth Implicit Flow](http://openid.net/specs/openid-connect-implicit-1_0.html), a mechanism to grant access to users that minimizes exposure of secret keys. This is the preferred method for Javascript-based, browser-side applications where the request details for authentication might be exposed.
This interaction facilitates logging a user into Humanitarian ID and identifying that user to your application for local authentication.

[[images/simple_auth_process.png]]