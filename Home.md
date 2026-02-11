`Filuet.Pay` is a payment gateway that provides online payments in Europe, Caucasus, South, Central and East Asia.

## Testing environment

Api url: https://filuet-payment-gateway-dev.azurewebsites.net<br/>
Username/password: contact your manager to get access

Try [Postman collection](https://documenter.getpostman.com/view/33984706/2sBXc7L4mM).
Check out Filuet.Pay [SDK](https://www.nuget.org/packages/Filuet.Pay.SDK/)

## Payment flow
The payment process consists of several steps:

0. Set up [Callback and Redirect url](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#redirection)
1. [Get authentication token](/Filuet/Filuet.PaymentGateway/wiki/Authentication)
2. [Initialize a new payment](/Filuet/Filuet.PaymentGateway/wiki/Payment)<br/>
2.1. Optional: [Setting up recurring payments](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Recurring-payments)
3. [Generate Payment link / QR](/Filuet/Filuet.PaymentGateway/wiki/Get-Payment-link-or-QR-with-payment-link)
4. Pay by card / with QR on the payment provider's page
5. Process the [Callback](/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#callback)

```mermaid
graph TD;
 A[1. Authentication] --> B[2. Create a payment];
 B[2. Create a payment] --> C[3. Generate Payment link / QR];
 B[2. Create a payment] --> F[2.1. Subscribe to recurring payments];
 F[2.1. Subscribe to recurring payments] --> C[3. Generate Payment link / QR];
 C[3. Generate Payment link / QR] --> D[4. Payment];
 D[4. Payment] --> E[5. Callback];
 D[4. Payment] --> H[6. Browser redirection];
 E[5. Callback] --> E[5. Callback];
```