# Accepting payments for an order using Apple Pay

---
**Note for iOS projects** 
> If your project is using iOS deployment target 10, you need to increase it to 11.

> In order to upgrade the versions do the following changes.
> * Change the iOS deployment version in your-project/ios/Podfile as follows platform :ios, '11.0'
> * Open the .xcworkspacefile inside the following directory your-project/ios/yourproject.xcworkspace and change the deployment target to 11.0.
---

To accept payments using Apple Pay, you need to first create a merchant ID and configure your iTunes account to enable Apple Pay. Visit our [Apple Pay](https://docs.ngenius-payments.com/reference/apple-pay-1) on enabling Apple Pay in your account

### Apple Pay example

``` javascript
import { initiateApplePay } from '@network-international/react-native-ngenius';

// order is the order response received from NGenius create order API
// mid is the merchant ID that is generated in the Apple developer portal
// countryCode is the country code of the transaction country Eg: AE for UAE
const makeApplePayPayment = async () => {
    try {
      const resp = await initiateApplePay(order, {
        merchantIdentifier: '', // Merchant ID created in Apple's portal
        countryCode: '', // Country code of the order
        merchantName: '', // name of the merchant to be shown in Apple Pay button
      });
    } catch (err) {
      console.log({ err });
    }
};
```

### Check if Apple Pay is enabled

``` javascript
import { isApplePaySupported } from '@network-international/react-native-ngenius';

const isApplePayEnabled = await isApplePaySupported();
```