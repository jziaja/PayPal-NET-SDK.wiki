For those looking to hit the ground running...

# 1. Install the SDK

````
PM> Install-Package PayPal
````

# 2. Configure the SDK

Add the following to your **web.config** or **app.config**

````xml
<configuration>
  <configSections>
    <section name="paypal" type="PayPal.SDKConfigHandler, PayPal" />
  </configSections>

  <!-- PayPal SDK settings -->
  <paypal>
    <settings>
      <add name="mode" value="sandbox"/>
      <add name="clientId" value="_client_Id_"/>
      <add name="clientSecret" value="_client_secret_"/>
    </settings>
  </paypal>
</configuration>
````

# 3. Authenticate

````csharp
using PayPal.Api;

// Get a reference to the config
var config = ConfigManager.Instance.GetProperties();

// Use OAuthTokenCredential to request an access token from PayPal
var accessToken = new OAuthTokenCredential(config).GetAccessToken();

// Store the access token in an APIContext object that will be used with each SDK call.
var apiContext = new APIContext(accessToken);
````

# 4. Make Your First Call

````csharp
var payment = Payment.Get(apiContext, "PAY-0XL713371A312273YKE2GCNI");
````

# 5. Profit...

...with PayPal!