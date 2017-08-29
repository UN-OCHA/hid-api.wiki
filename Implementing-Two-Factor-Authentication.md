# Disclaimer

Currently, two-factor authentication within HID is just a proof-of-concept. We do not recommend using it in your application to do more than just "give it a try".

# 2FA methods

HID supports 2 two-factor authentication methods:

* 2FA via an application (such as for example Google Authenticator)
* 2FA via SMS

2FA via SMS is currently being worked on and documentation will be added when this method will be available.

# Enabling 2FA via an application

In order to enable 2FA via an application, your client application will need to use the following API methods in this order:

1. (POST /api/v2/totp/qrcode)[https://api2.dev.humanitarian.id/docs/#!/totp/post_totp_qrcode]: this method will generate a QRCode (as a base64 image URL). This QRCode will need to be read by Google Authenticator (or any other 2FA application) so that the 2FA key can be added to the user's 2FA application.
2. (POST /api/v2/totp)[https://api2.dev.humanitarian.id/docs/#!/totp/post_totp]: call this method with, in the request payload `{method: 'app'}` and, in the `X-HID-TOTP` header, the 2FA code. This will enable 2FA for the current user.
3. (GET /api/v2/totp)[https://api2.dev.humanitarian.id/docs/#!/totp/get_totp]: call this method with, in the `X-HID-TOTP` request header, the value of the 2FA code. If you get an empty 200 response, it means that the code is valid. This method is there for testing purposes only.
4. (DELETE /api/v2/totp)[https://api2.dev.humanitarian.id/docs/#!/totp/delete_totp]: call this method to disable TOTP