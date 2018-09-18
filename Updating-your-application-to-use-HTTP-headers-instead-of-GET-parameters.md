Currently, HID allows you to send your access token or JSON Web Tokens via the "Authorization" HTTP header or via a URL query parameter.

For security reasons, the possibility to send your token via a URL query parameter will be removed in the near future. You will therefore need to update your client application to make sure that it sends its access token via the "Authorization" HTTP header instead.

If you are using Hybridauth, all you need to do is to update to the latest 2.x version of Hybridauth, 2.12.0: https://github.com/hybridauth/hybridauth/releases/tag/v2.12.0. v2.12.0 contains this Pull Request, which updates Hybridauth to use HTTP headers instead of a query parameter:
https://github.com/hybridauth/hybridauth/pull/977

If you are not using Hybridauth, you will need to update your application manually. Feel free to use the Pull Request provided above as an example of how you can modify your code to make your application compliant.