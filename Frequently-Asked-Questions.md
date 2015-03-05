The following are a list of frequently asked questions regarding the PayPal .NET SDK.

### How do I target the live or sandbox PayPal services?

In order to target the live or sandbox PayPal services, you will need to change the following information in your project's **web.config** or **app.config** file:

* Change `mode` to `live` or `sandbox`
* Change `clientId` and `clientSecret` to the corresponding credentials for either live or sandbox

For more information regarding the configuration settings, refer to the table described in the [[Configuring the SDK|Configuration]] page.