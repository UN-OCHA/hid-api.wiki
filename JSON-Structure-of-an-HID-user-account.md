Below is the structure of an HID user account, as it is provided by the API when you request a specific user. It is also the structure of what is provided by a call to /account.json when you use OAuth2 / OpenID connect integration.

    {
      "_id":"58e493063f0e0d00aeec0b82",
      "updatedAt":"2017-09-05T08:52:59.611Z",
      "createdAt":"2015-02-18T14:17:08.313Z",
      "given_name":"Guillaume", // OIDC standard claim
      "family_name":"Viguier", // OIDC standard claim
      "email":"guillaume@viguierjust.com", // OIDC standard claim
      "user_id":"guillaume@viguierjust.com_1424269028313", // Legacy user_id: this is the attribute that was used by HID v1 for user identification. This is a non-standard attribute which should not be used anymore (you should use "sub" instead) but it is kept for compatibility reasons.
      "__v":33,
      "appMetadata":{ ... }, // Attribute which your app can use to store data concerning the user. Please email us at info@humanitarian.id if you want to use it.
      "job_title":"Consultant",
      "legacyId":"54ed7ffe8d62691db736b1d5", // The ID of the user in HID v1
      "location":{"country":{"name":"France","id":"hrinfo_loc_256"},"tempId":"hrinfo_loc_256-0"},
      "organization":{"list":"58e39b16ab77c100ae45ecda","acronym":"OCHA","visibility":"all","name":"United Nations Office for the Coordination of Humanitarian Affairs (OCHA)","_id":"58e5028a3f0e0d00aeee64e2","createdAt":"2017-04-05T14:43:22.848Z","deleted":false,"remindedCheckin":false,"remindedCheckout":false,"pending":false,"managers":[],"acronyms":[{"language":"en","text":"OCHA","_id":"58e39b16ab77c100ae45ecdb"},{"language":"fr","text":"OCHA","_id":"58e39d30ab77c100ae46291f"},{"language":"es","text":"OCAH","_id":"58e39f3eab77c100ae46550d"}],"names":[{"language":"en","text":"United Nations Office for the Coordination of Humanitarian Affairs (OCHA)","_id":"58e522eb097b1100aeee93d3"},{"language":"fr","text":"Bureau de la coordination des affaires humanitaires des Nations Unies (OCHA)","_id":"58e522eb097b1100aeee93d4"},{"language":"es","text":"Oficina de Coordinación de Asuntos Humanitarios de las Naciones Unidas (OCAH)","_id":"58e522eb097b1100aeee93d5"}]},
      "phone_number":"+41225192154", // OIDC standard claim
      "phone_number_type":"Landline",
      "status":"Humanitarian ID lead developer",
      "name":"Guillaume Viguier", // OIDC standard claim
      "zoneinfo":"Africa/Accra", // OIDC standard claim
      "picture":"https://api.humanitarian.id/assets/pictures/58e493063f0e0d00aeec0b82.jpg", // OIDC standard claim
      "totp":false, // Whether TOTOP (2FA) is enabled for this user
      "authOnly":false, // Whether this user is using the HID application or only the authentication integration
      "deleted":false, // Whether this user is disabled or not
      "connections":[...], // Connections of this user
      "subscriptions":[{"_id":"58e4c16e3f0e0d00aeed40f0","service":{"_id":"58e4bcab3f0e0d00aeeccdac","name":"Humanitarian ID News"},"email":"guillaume@viguierjust.com"},...], // Subscriptions of this user to services (Mailchimps or Google Groups)
      "authorizedClients":[{"_id":"58e578e78df1e300ae1ca1c8","id":"hrinfo-prod","name":"HumanitarianResponse.info"},...], // Client applications authorized by this user for OAuth integration
      "offices":[],
      "disasters":[],
      "bundles":[],
      "operations":[],
      "lists":[{"list":"58e5f3ce0fbcf200ad5327c3","name":"The Penguin's list","visibility":"all","_id":"58e5f4180fbcf200ad5327d3","owner":"58e5e612be84ed00adffc934","createdAt":"2017-04-06T07:54:00.014Z","deleted":false,"remindedCheckin":false,"remindedCheckout":false,"pending":false,"managers":["58e5e612be84ed00adffc934"],"acronyms":[],"names":[]}],
      "favoriteLists":[],
      "expires":"1900-01-01T00:00:00.000Z",
      "is_ghost":false, // Whether this user is a ghost user
      "is_orphan":false, // Whether this user is an orphan
      "isManager":false, // Whether this user is a manager
      "is_admin":true, // Whether this user is an administrator
      "locationsVisibility":"anyone",
      "locations":[{"country":{"id":"hrinfo_loc_256","name":"France"},"tempId":"hrinfo_loc_256-0"}],
      "functional_roles":[...],
      "job_titles":["Consultant"],
      "phonesVisibility":"connections",
      "phone_numbers":[{"type":"Landline","number":"+41225192154","_id":"58e4c16e3f0e0d00aeed40eb","validated":false},{"type":"Landline","number":"+33486582348","_id":"58e4c16e3f0e0d00aeed40ea","validated":false},{"type":"Mobile","number":"+33760700433","_id":"58e4c16e3f0e0d00aeed40ec","validated":false}],
      "organizations":[...],
      "locale":"en", // OIDC standard claim
      "websites":[{"url":"http://www.viguierjust.com"}],
      "voips":[],
      "verified":true, // Whether this user is verified
      "emailsVisibility":"anyone",
      "emails":[{"type":"Work","email":"guillaume@viguierjust.com","_id":"58e493063f0e0d00aeec0b83","validated":true}], // Secondary (and primary) email of this user
      "timesRemindedVerify":0,
      "email_verified":true, // OIDC standard claim
      "sub":"58e493063f0e0d00aeec0b82", // OIDC standard claim. On a new website, this is the attribute you should use to uniquely identify an HID user
      "id":"58e493063f0e0d00aeec0b82" // Unique ID of a user (same as sub)
    }

For a list of OpenID Connect standard claims: <https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims>