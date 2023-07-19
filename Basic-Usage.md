## Card payment example

```javascript
import { initiateCardPayment } from '@network-international/react-native-ngenius';

// order is the order response received from NGenius create order API
const makeCardPayment = async () => {
    try {
      const resp = await initiateCardPayment(order);
    } catch (err) {
      console.log({ err });
    }
};
```

## Configure SDK language
``` javascript
import { configureSDK } from '@network-international/react-native-ngenius';

configureSDK({
      shouldShowOrderAmount: true
});
```