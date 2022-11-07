Welcome to **Filuet.Checkout** wiki!

Filuet.Checkout is a payment gateway of Filuet that provides payments in the countries below:

* [Azerbaijan](https://www.kapitalbank.az/)
* [Armenia](https://www.inecobank.am/)
* [Cambodia](https://www.payway.com.kh/)
* [Estonia](https://klix.app/)
* [Georgia](https://unipay.com/)
* [Indonesia](https://cashlez.com/)
* [Latvia](https://klix.app/)
* [Lithuania](https://klix.app/)
* [Russian Federation](/Filuet/Filuet.PaymentGateway/wiki/Payment#russian-federation)
* [Uzbekistan](https://business.payme.uz/uz)

## Payment flow
Filuet.Checkout payment flow consists of several consecutive steps:

1. [Get auth token](/Filuet/Filuet.PaymentGateway/wiki/Authentication)
2. [Create transaction](/Filuet/Filuet.PaymentGateway/wiki/Transaction)
>2.1. Optional: [recurring payments](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Recurring-payments)
3. [Generate Payment link / QR](/Filuet/Filuet.PaymentGateway/wiki/Get-Payment-link-or-QR-with-payment-link)
4. [Pay by card / by QR](/Filuet/Filuet.PaymentGateway/wiki/Payment)
5. Send [callback request](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#callback) to the consumer and schedule long-term confirmation if the consumer doesn't respond
6. [Redirect](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#redirection) customer browser to your website

```mermaid
graph TD;
 A[1. Authentication] --> B[2. Create a transaction];
 B[2. Create transaction] --> C[3. Get payment link];
 B[2. Create transaction] --> F[2.1. Subscribe to recurring payments];
 F[2.1. Subscribe to recurring payments] --> C[3. Get payment link];
 C[3. Get payment link] --> D[4. Payment];
 D[4. Payment] --> E[5. Callback];
 D[4. Payment] --> H[6. Browser redirection];
 E[5. Callback] --> E[5. Callback];
```
## Author
igor.gutsaev@filuet.com
<br>
https://github.com/IgorGutsaev