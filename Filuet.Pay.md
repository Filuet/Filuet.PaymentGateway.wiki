`Filuet.Pay` is a payment gateway that provides online payments in Europe, Caucasus, South, Central and East Asia.

## Testing environment

Api url: https://filuet-payment-gateway-dev.azurewebsites.net<br/>
Username/password: contact your manager to get access

## Payment flow
The payment process consists of several steps:

0. Set up [Callback and Redirect](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#redirection) url
1. [Get authentication token](/Filuet/Filuet.PaymentGateway/wiki/Authentication)
2. [Initialize payment transaction](/Filuet/Filuet.PaymentGateway/wiki/Transaction)<br/>
2.1. Optional: [Setting up recurring payments](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Recurring-payments)
3. [Generate Payment link / QR](/Filuet/Filuet.PaymentGateway/wiki/Get-Payment-link-or-QR-with-payment-link)
4. [Pay by card / with QR](/Filuet/Filuet.PaymentGateway/wiki/Payment)
5. Process the [callback ](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#callback) with the payment result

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