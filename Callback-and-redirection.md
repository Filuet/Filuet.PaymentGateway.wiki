There are 2 types of links to provide communication between Filuet.Checkout and consumer:

* **Redirect uri** is the route to redirect the customer at the end of the payment session.
* **Callback uri** to notify the consumer about any changes in the payment status

### Redirection
Consumer must ensure 3 <u>frontend</u> URIs to inform customers about their payments:

> Approval link to confirm successful payment
>```
>[GET] https://{redirectUri}/approved?paymentId={payment.ID}
>```

> Cancellation link to handle a case in which the buyer changed his mind about making a payment
>```
>[GET] https://{redirectUri}/cancelled?paymentId={payment.ID}
>```

>A link to inform a buyer when his payment transaction was declined by the bank
>```         
>[GET] https://{redirectUri}/declined?paymentId={payment.ID}
>```

To specify redirect uri use the request:

>```
>[PUT] https://{baseUrl}/api/v1/settings/redirectUri
>```
> ##### body
>```
>"{redirectUri}"
>```

### Callback

The consumer must ensure a <u>backend</u> callback uri to track payment status changes:  

>```
>[POST] https://{callbackUri}/
>```
> ##### incoming request body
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
>    "author": "",
>    "description": "",
>    "customerInfo": "",
>    "idempotencyKey": "22e57c9b-7bcf-4c5a-b8b6-33ffb2b6d401",
>    "method": "Card" // to distinguish 'Card' from 'Wire' payments
>}
>```

List of possible payment states

 - notfound
 - pending
 - approved
 - cancelled
 - declined
 - refunded
 - expired
 - reversed
 - reserved

To specify callback behavior use the request:

 
>```
>[PUT] https://{baseUrl}/api/v1/settings/callback
>```
> ##### body
>``` json
>{
>    "uri": "https://{consumersUrl}/callback/",
>    "notificationChekpoints": [5, 15, 30, 300, 3600, 86400], 
>    "immediateAttemptsQty": 3
>}
>```

- **Uri** is the address to which the callback is sent.
- **NotificationChekpoints**: if the consumer doesn't respond to Filuet.Checkout, the system will make several attempts after T1, T2, T3... minutes to commit the callback. The notification process stops after the first successful request (code 200 received)
- **ImmediateAttemptsQty** is the number of requests to be sent immediately. The notification process stops after the first successful request (code 200 received)

`Important` After the URIs were specified you can find them in your [Filuet.Checkout setting](/Filuet/Filuet.PaymentGateway/wiki/User-settings)