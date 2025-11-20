**Platform**: Android only

Google Pay provides a secure and convenient way for users to make payments in your app. This guide explains how to integrate Google Pay with the NGenius React Native SDK.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Testing](#testing)
- [FAQ & Troubleshooting](#faq--troubleshooting)

---

## Prerequisites

### Android Manifest Configuration

Inside your `AndroidManifest.xml` file, add the following meta-data:

```xml
<application
  ...>
  
  <!-- Enable Google Wallet API -->
  <meta-data
    android:name="com.google.android.gms.wallet.api.enabled"
    android:value="true" />
    
  <activity ...>
    ...
  </activity>
</application>
```

### Network International Credentials

You'll need the following from Network International:

- **gateway**: Gateway name (e.g., `"networkinternational"`)
- **gatewayMerchantId**: Your gateway merchant ID
- **merchantName**: Your merchant name to display in Google Pay sheet
- **environment**: `'TEST'` for testing or `'PRODUCTION'` for live transactions
- **API URLs**: Base URLs for your environment (dev/production)

Contact Network International support to obtain these credentials.

---

## Installation

The Google Pay dependency is already included in the SDK. No additional installation steps are required.

**Included in SDK**:
```gradle
implementation 'com.google.android.gms:play-services-wallet:19.4.0'
```

**Note**: `com.google.android.gms:play-services-wallet` is the official Google Play Services library for Google Pay integration. The SDK uses version 19.4.0, which is compatible with the latest Google Pay features and bug fixes.

---

## Configuration

### Step 1: Check Google Pay Support

Before showing the Google Pay button, check if the device supports Google Pay:

```javascript
import { isGooglePaySupported } from '@network-international/react-native-ngenius';

const checkGooglePay = async () => {
  try {
    const isSupported = await isGooglePaySupported({
      environment: 'TEST' // or 'PRODUCTION'
    });
    
    if (isSupported) {
      console.log('Google Pay is available');
      // Show Google Pay button
    } else {
      console.log('Google Pay is not available');
      // Hide Google Pay button
    }
  } catch (error) {
    console.error('Error checking Google Pay support:', error);
  }
};
```

### Step 2: Display Google Pay Button

Conditionally render the Google Pay button based on availability:

```javascript
import React, { useState, useEffect } from 'react';
import { View, TouchableHighlight, Text } from 'react-native';
import { isGooglePaySupported } from '@network-international/react-native-ngenius';

const PaymentScreen = () => {
  const [showGooglePay, setShowGooglePay] = useState(false);

  useEffect(() => {
    const checkGooglePay = async () => {
      try {
        const isEnabled = await isGooglePaySupported({ environment: 'TEST' });
        setShowGooglePay(isEnabled);
      } catch (e) {
        setShowGooglePay(false);
      }
    };
    checkGooglePay();
  }, []);

  return (
    <View>
      {showGooglePay && (
        <TouchableHighlight onPress={handleGooglePayPress}>
          <Text>Pay with Google Pay</Text>
        </TouchableHighlight>
      )}
    </View>
  );
};
```

---

## Usage

### Complete Google Pay Payment Flow

```javascript
import {
  initiateGooglePay,
  isGooglePaySupported
} from '@network-international/react-native-ngenius';
import {
  createToken,
  createOrder,
  getGooglePayConfig,
  acceptGooglePay
} from './your-api-helpers';

// Recommended: Store API URLs in configuration
const PAYPAGE_API_URL = 'https://paypage-dev.platform.network.ae'; // or production URL
const GATEWAY_API_BASE_URL = 'https://api-gateway-dev.ngenius-payments.com'; // or production URL

const makeGooglePayPayment = async () => {
  try {
    // 1. Create access token
    const accessToken = await createToken();
    
    // 2. Fetch Google Pay configuration (optional, can be cached)
    const googlePayConfig = await getGooglePayConfig(accessToken);
    
    // 3. Create order
    const order = await createOrder(accessToken, amount);
    
    // 4. Verify Google Pay is supported for this order
    const supportedWallets = order.paymentMethods?.wallet || [];
    if (!supportedWallets.includes('GOOGLE_PAY')) {
      throw new Error('Google Pay is not enabled for this outlet');
    }
    
    // 5. Extract Google Pay accept URL from order response
    let googlePayAcceptUrl = 
      order._embedded?.payment?.[0]?._links?.['payment:google_pay']?.href ||
      order._embedded?.payment?.[0]?._links?.googlePayLink?.href;
    
    // 6. If URL not in links, construct it manually
    if (!googlePayAcceptUrl) {
      const outletId = order.outletId || order._embedded?.payment?.[0]?.outletId;
      const orderRef = order.reference;
      const paymentRef = order._embedded?.payment?.[0]?.reference;
      
      if (outletId && orderRef && paymentRef) {
        // Use PayPage API endpoint (recommended pattern)
        // PayPage API uses: /api/outlets/.../google-pay/accept
        googlePayAcceptUrl = `${PAYPAGE_API_URL}/api/outlets/${outletId}/orders/${orderRef}/payments/${paymentRef}/google-pay/accept`;
        
        // Alternative: Gateway API endpoint
        // Gateway API uses: /transactions/outlets/.../google-pay/accept
        // googlePayAcceptUrl = `${GATEWAY_API_BASE_URL}/transactions/outlets/${outletId}/orders/${orderRef}/payments/${paymentRef}/google-pay/accept`;
      } else {
        throw new Error('Google Pay accept URL not found and cannot be constructed');
      }
    }
    
    // 7. Initiate Google Pay payment
    const resp = await initiateGooglePay(order, {
      merchantName: googlePayConfig.merchantInfo?.name || 'Your Merchant Name',
      gateway: googlePayConfig.gatewayName || 'networkintl',
      gatewayMerchantId: googlePayConfig.merchantGatewayId || 'YOUR_GATEWAY_MERCHANT_ID',
      environment: googlePayConfig.environment || 'TEST',
      merchantId: googlePayConfig.merchantGatewayId || 'YOUR_GATEWAY_MERCHANT_ID',
      merchantOrigin: googlePayConfig.merchantOrigin || 'https://your-merchant-origin.com',
    });
    
    if (!resp.token) {
      throw new Error('Google Pay token not received');
    }
    
    // 8. Accept Google Pay payment using the accept endpoint
    const tokenString = typeof resp.token === 'string' ? resp.token : JSON.stringify(resp.token);
    await acceptGooglePay(accessToken, googlePayAcceptUrl, tokenString);
    
    // Payment successful
  } catch (err) {
    // Handle error
    console.error('Google Pay payment failed:', err);
  }
};
```

### Configuration Parameters

The `googlePayConfig` object requires the following parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `merchantName` | string | Yes | The name of your merchant to be displayed in the Google Pay sheet |
| `gateway` | string | Yes | Gateway name provided by Network International (e.g., `"networkintl"`) |
| `gatewayMerchantId` | string | Yes | Your gateway merchant ID provided by Network International |
| `environment` | string | Yes | Either `"TEST"` for testing or `"PRODUCTION"` for live transactions |
| `merchantId` | string | No | Your Google Pay merchant ID for production use (optional) |
| `merchantOrigin` | string | No | Your merchant origin URL (optional, used for web payments) |

---

## Testing

### Testing on Emulator

1. **Setup Google Account**:
   - Open Settings on the emulator
   - Go to Accounts → Add account → Google
   - Sign in with your Google account

2. **Install Google Pay**:
   - Open Play Store
   - Search for "Google Pay" or "Google Wallet"
   - Install the app

3. **Test Cards**:
   - Google Pay automatically provides test cards in TEST environment
   - No need to manually add cards for testing
   - Test cards will appear automatically when you initiate a payment

4. **Test Payment**:
   - Open your app
   - Tap the Google Pay button
   - Google Pay payment sheet should appear
   - Select the test card
   - Complete the payment

### Testing on Real Device (Recommended)

For the best testing experience and to avoid emulator limitations:

1. Connect your Android device via USB
2. Enable Developer Mode and USB Debugging
3. Run `yarn android` or `react-native run-android`
4. Ensure Google Pay is configured on the device
5. Test the full payment flow

**Note**: Real device testing provides the most accurate experience for Google Pay.

---

## FAQ & Troubleshooting

### Q: Google Pay button doesn't appear

**Make sure**:
- The device supports Google Pay (`isGooglePaySupported` returns `true`)
- Google Play Services are installed and up to date
- The user has added at least one card to Google Pay
- The `<meta-data>` tag is added to your `AndroidManifest.xml`

### Q: Payment fails with "Google Pay is not enabled for this outlet"

**This means**:
- Google Pay is not configured for your outlet in the Network International backend
- The order response doesn't include `GOOGLE_PAY` in `paymentMethods.wallet`
- The order response doesn't include the `payment:google_pay` link

**Solution**:
- Contact Network International support to enable Google Pay for your outlet
- Verify that Google Pay is properly configured in your outlet settings

### Q: Payment fails with "Configuration error"

**Verify that**:
- `gateway` and `gatewayMerchantId` are correctly provided by Network International
- The order amount and currency code are valid
- Your app's package name is registered with Network International
- You're using the correct `environment` (`'TEST'` or `'PRODUCTION'`)

### Q: "This merchant is having trouble accepting your payment" error

**This usually means**:
- The gateway configuration is incorrect
- The merchant account is not properly configured for Google Pay
- Contact Network International support to verify your Google Pay setup

### Q: How do I get gateway credentials?

Contact Network International support to obtain:
- Your `gateway` name
- Your `gatewayMerchantId`
- Any additional configuration required for Google Pay integration

### Q: What do I do with the token after receiving it?

After `initiateGooglePay` returns a token, you need to send it to the Google Pay accept endpoint:

1. Get the Google Pay accept URL from the order response:

   ```javascript
   const googlePayAcceptUrl = 
     order._embedded?.payment?.[0]?._links?.['payment:google_pay']?.href ||
     order._embedded?.payment?.[0]?._links?.googlePayLink?.href;
   ```

2. If the URL is not in the order response, construct it manually:

   ```javascript
   // Recommended: Use PayPage API endpoint
   const PAYPAGE_API_URL = 'https://paypage-dev.platform.network.ae'; // or production URL
   const googlePayAcceptUrl = 
     `${PAYPAGE_API_URL}/api/outlets/${outletId}/orders/${orderRef}/payments/${paymentRef}/google-pay/accept`;
   
   // Alternative: Gateway API endpoint
   const GATEWAY_API_BASE_URL = 'https://api-gateway-dev.ngenius-payments.com'; // or production URL
   const googlePayAcceptUrl = 
     `${GATEWAY_API_BASE_URL}/transactions/outlets/${outletId}/orders/${orderRef}/payments/${paymentRef}/google-pay/accept`;
   ```

3. Send a POST request to the accept endpoint with `?isWebPayment=true`:

   **For PayPage API** (recommended):
   ```http
   POST {googlePayAcceptUrl}?isWebPayment=true
   Access-Token: YOUR_ACCESS_TOKEN
   Payment-Token: YOUR_ACCESS_TOKEN
   X-Forwarded-For: 1.1.1.1
   Content-Type: application/vnd.ni-payment.v2+json
   Accept: application/vnd.ni-payment.v2+json
   
   Body: { "token": "..." }
   ```

   **For Gateway API**:
   ```http
   POST {googlePayAcceptUrl}?isWebPayment=true
   Authorization: Bearer YOUR_ACCESS_TOKEN
   Content-Type: application/vnd.ni-payment.v2+json
   Accept: application/vnd.ni-payment.v2+json
   
   Body: { "token": "..." }
   ```

   The token should be a JSON string (as returned by `initiateGooglePay`).

   **Note**: The SDK automatically handles the correct headers based on the API endpoint URL.

### Q: Does Google Pay work on iOS?

**No**. Google Pay is Android-only. For iOS payments, use [Apple Pay](./Apple-Pay).

### Q: Can I test Google Pay without a real device?

Yes, you can test on an emulator, but you'll need to:
- Set up a Google account on the emulator
- Install Google Pay/Google Wallet
- Test cards will appear automatically in TEST environment

However, **testing on a real device is strongly recommended** for the most accurate experience.

### Q: What's the difference between TEST and PRODUCTION environment?

- **TEST**: Use this during development and testing. Payments won't be processed.
- **PRODUCTION**: Use this for live payments. Real transactions will be processed.

### Q: What's the difference between PayPage API and Gateway API?

- **PayPage API** (`paypage-dev.platform.network.ae` or `paypage.platform.network.ae`):
  - Uses `/api/outlets/...` endpoint pattern
  - Requires `Access-Token`, `Payment-Token`, and `X-Forwarded-For` headers
  - Recommended for Google Pay integration

- **Gateway API** (`api-gateway-dev.ngenius-payments.com` or `api-gateway.ngenius-payments.com`):
  - Uses `/transactions/outlets/...` endpoint pattern
  - Requires `Authorization: Bearer` header
  - Alternative option for Google Pay integration

The SDK automatically selects the correct headers based on the API endpoint URL.

---

## Error Codes

| Error | Description | Solution |
|-------|-------------|----------|
| `Not Supported` | Google Pay is not available on this device/platform | Check device compatibility and Google Pay setup |
| `Aborted` | User cancelled the payment | Handle gracefully in your app |
| `Configuration Error` | Invalid gateway or merchant ID | Verify credentials with Network International |
| `WalletMerchantError` | Missing `<meta-data>` in AndroidManifest | Add the required meta-data tag |

---

## Additional Resources

- [Google Pay Android Integration Guide](https://developers.google.com/pay/api/android/overview)
- [Network International Developer Portal](https://developer.network.ae/)
- [React Native NGenius SDK - Home](./Home)
- [React Native NGenius SDK - Basic Usage](./Basic-Usage)

---

## Support

For issues related to:
- **Google Pay integration**: Contact Network International support
- **SDK implementation**: Open an issue on [GitHub](https://github.com/network-international/react-native-ngenius/issues)
- **Google Pay API**: Check [Google Pay documentation](https://developers.google.com/pay)

---

*Last updated: November 20, 2025*

