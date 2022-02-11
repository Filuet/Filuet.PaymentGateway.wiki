Welcome to **Filuet.Checkout** wiki!

Filuet.Checkout is a payment gateway of Filuet that provides payments in the countries below:

* Azerbaijan
* Armenia
* Cambodia
* Estonia
* Georgia
* Latvia
* Lithuania
* Uzbekistan

## Payment flow
Filuet.Checkout payment flow consists of several consecutive steps:

1. Get auth token
2. Create Transaction
3. Generate Payment link / QR code
4. Pay by card / by QR
5. Send callback request to the consumer and schedule long-term confirmation if the consumer doesn't respond
6. Redirect customer browser to the web-site

``` mermaid
 graph TD;
 A[1. Authorization] --> B[2. Create a transaction];
 B[2. Create a transaction] --> C[3. Get payment link];
 C[3. Get payment link] --> D[4. Payment];
 D[4. Payment] --> E[5. Callback];
 D[4. Payment] --> H[6. Browser redirection];
 E[5. Callback] --> E[5. Callback];
```

## Author
igor.gutsaev@filuet.ru
<br>
https://github.com/IgorGutsaev