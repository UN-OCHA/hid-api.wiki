Below is the structure of an HID user account, as it is provided by the API when you request a specific user via authenticated request to `/account.json` during OpenID Connect operations.

```js
{
  // HID internal ID of a user (same as sub)
  "id":"58e493063f0e0d00beec0b82",

  // OIDC standard claim. Use this attribute to uniquely identify an HID user.
  "sub":"58e493063f0e0d00beec0b82",

  // OIDC standard claim
  "email":"john@doe.com",
  // OIDC standard claim
  "email_verified":true,

  // OIDC standard claim
  "name":"John Doe",
  // OIDC standard claim
  "given_name":"John",
  // OIDC standard claim
  "family_name":"Doe",

  // Legacy user_id: this is the attribute that was used by HID v1 for user identification.
  // This is a non-standard attribute which should not be used anymore, but it is kept for
  // compatibility reasons. If configuring a new website, use "sub" instead.
  "user_id":"john@doe.com_1424269028313",

  // OIDC required property.
  "iss": "https://auth.humanitarian.id"
}
```

For a list of OpenID Connect standard claims: <https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims>