## Prerequisite

Inside your `AndroidManifest.xml` file add the following meta-data:

```xml
<application
  ......
  <meta-data
    android:name="com.google.android.gms.wallet.api.enabled"
    android:value="true" />
  ......
</application>
```

## Google Pay example

```javascript
import {
  initiateGooglePay,
  isGooglePaySupported
} from '@network-international/react-native-ngenius';

// Check if Google Pay is supported
const isGooglePayEnabled = await isGooglePaySupported({ environment: 'TEST' });

// order is the order response received from NGenius create order API
// googlePayConfig contains configuration provided by Network International
const makeGooglePayPayment = async () => {
  try {
    const resp = await initiateGooglePay(order, {
      merchantName: '', // name of the merchant
      gateway: '', // gateway name provided by Network International (e.g., "networkintl")
      gatewayMerchantId: '', // gateway merchant ID provided by Network International
      environment: 'TEST', // 'TEST' or 'PRODUCTION'
    });
    
    // resp.token contains the Google Pay token
    // Send this token to your backend to process the payment
    const paymentUrl = order._links['payment:google_pay']?.href || 
                       order._embedded?.payment[0]?._links['payment:google_pay']?.href;
    
    if (paymentUrl) {
      await fetch(paymentUrl, {
        method: 'POST',
        headers: {
          'Authorization': 'Bearer YOUR_ACCESS_TOKEN',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ token: resp.token })
      });
    }
  } catch (err) {
    console.log({ err });
  }
};
```

## Check if Google Pay is enabled

```javascript
import { isGooglePaySupported } from '@network-international/react-native-ngenius';

const isGooglePayEnabled = await isGooglePaySupported({ environment: 'TEST' });
```

## Configuration Parameters

The Google Pay configuration requires the following parameters:

- **merchantName** - The name of your merchant to be displayed in the Google Pay sheet
- **gateway** - Gateway name provided by Network International (e.g., `"networkintl"`)
- **gatewayMerchantId** - Your gateway merchant ID provided by Network International
- **environment** - Either `"TEST"` for testing or `"PRODUCTION"` for live transactions
- **merchantId** (optional) - Your Google Pay merchant ID for production use

## Testing Google Pay

For testing Google Pay integration:

1. Use `environment: 'TEST'` in your configuration
2. Add a test card to Google Pay on your test device
3. Ensure your device has Google Play Services installed
4. The device must support NFC for physical cards

## FAQ & Troubleshooting

**Q: Google Pay button doesn't appear**

Make sure:
- The device supports Google Pay (`isGooglePaySupported` returns `true`)
- Google Play Services are installed and up to date
- The user has added at least one card to Google Pay

**Q: Payment fails with "Configuration error"**

Verify that:
- `gateway` and `gatewayMerchantId` are correctly provided by Network International
- The order amount and currency code are valid
- Your app's package name is registered with Network International

**Q: How do I get gateway credentials?**

Contact Network International support to obtain:
- Your `gateway` name
- Your `gatewayMerchantId`
- Any additional configuration required for Google Pay integration

**Q: What do I do with the token after receiving it?**

After `initiateGooglePay` returns a token, you need to send it to your backend. Your backend should then:
1. Get the Google Pay payment link from the order response (`order._links['payment:google_pay'].href`)
2. Send a POST request to that endpoint with the token: `POST {paymentUrl} Body: { "token": "..." }`
3. Use your access token in the Authorization header

