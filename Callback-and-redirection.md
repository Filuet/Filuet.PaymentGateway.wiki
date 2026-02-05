Redirect URI and Callback are to be provided to ensure communication between Filuet.Pay and a user of the service:

* **Redirect URI** is a page to redirect payer at the end of the payment process
* **Callback** is to notify the user's backend about any changes in the payment status

### Redirection
It is necessary to ensure a web page where payers will be redirected after completing a payment.

In case of success the payer will be redirected to
```
https://{redirectUri}/approved?paymentId={payment.ID}
```
if the payment's been cancelled (e.g. the payer pressed Cancel button on the checkout page) then
```
https://{redirectUri}/cancelled?paymentId={payment.ID}
```
and if the transaction's been declined by the bank or payment system
```         
https://{redirectUri}/declined?paymentId={payment.ID}
```

See how to [set redirect URI](https://documenter.getpostman.com/view/33984706/2sBXc7L4mM#810f7359-13b2-4aa3-ad3d-6abfe8213383)

### Callback

Filuet.Pay fires a callback when the payment status changes:

>```
>[POST] https://{callbackUri}
>```
> ##### request body
>``` json
>{
>    "id": "a31e5007-53c8-420c-61bc-08d9790e8e6d",
>    "state": "approved",
>    "amount": {
>        "value": 1.00,
>        "currency": "AZN" 
>    },
>    "country": "AZ",
>    "transactionType": "sms",
>    "date": "2021-09-09 17:54:12+03:00Z",
>    "author": "1808A248-0055-4381-BB83-8490737F9806",
>    "description": "baz",
>    "customerInfo": {
>        "email": "foo.bar@baz.com",
>        "code": "CST_61",
>        "fullName": "Foo Bar",
>        "order": "3219316042",
>        "language": "en"
>    },
>    "idempotencyKey": "22e57c9b-7bcf-4c5a-b8b6-33ffb2b6d401",
>    "method": "Card",
>    "providerSessionId": "eecf9d553687dc283e288c8519a",
>    "provider": "Kapitalbank",
>    "profile": "",
>    "refunded": null,
>    "additionalInfo": null,
>}
>```

Read more about [callback format](https://documenter.getpostman.com/view/33984706/2sBXc7L4mM#0a65a2ad-51da-4eb8-b6b2-68ca95ad28be)

To specify callback behavior call the following api:
 
>```
>[PUT] https://{apiUrl}/api/v1/settings/callback
>```
> ##### body
>``` json
>{
>    "uri": "https://your-domain.com/api/payment-callback",
>    "notificationChekpoints": [5, 15, 30, 60, 1440], 
>    "immediateAttemptsQty": 3
>}
>```

- **Uri** is the address to which the callback is sent.
- **NotificationChekpoints**: if the consumer doesn't respond to Filuet.Pay, the system will make several attempts after T1, T2, T3... minutes to commit the callback. The notification process stops after the first successful request (code 200 received)
- **ImmediateAttemptsQty** is the number of requests to be sent immediately. The notification process stops after the first successful request (code 200 received)

Read more about [callback](https://documenter.getpostman.com/view/33984706/2sBXc7L4mM#0a65a2ad-51da-4eb8-b6b2-68ca95ad28be)

After the URIs were specified you can find them in your [Filuet.Pay setting](/Filuet/Filuet.PaymentGateway/wiki/User-settings)