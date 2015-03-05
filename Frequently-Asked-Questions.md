The following are a list of frequently asked questions regarding the PayPal .NET SDK.

* [How do I target the live or sandbox PayPal services?](#How do I target the live or sandbox PayPal services?)
* [I created a PayPal payment. What do I do now?](#I created a PayPal payment. What do I do now?)

## How do I target the live or sandbox PayPal services?

In order to target the live or sandbox PayPal services, you will need to change the following information in your project's **web.config** or **app.config** file:

* Change `mode` to `live` or `sandbox`
* Change `clientId` and `clientSecret` to the corresponding credentials for either live or sandbox

For more information regarding the configuration settings, refer to the table described in the [[Configuring the SDK|Configuration]] page.

## I created a PayPal payment. What do I do now?

The [PayPal Developer](https://developer.paypal.com/) site has a great overview of the [payment flow for PayPal payments](https://developer.paypal.com/docs/integration/web/accept-paypal-payment/).  It essentially boils down to the following steps:

1. **Create** a payment resource with `payment_method` set to `paypal`.
2. **Approve** the payment by redirecting the buyer to PayPal via the created payment's `approval_url` link.
3. **Execute** the payment after the user has provided their consent.
