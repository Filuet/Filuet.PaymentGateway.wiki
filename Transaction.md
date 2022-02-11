**Transaction** is an internal [Filuet.Checkout API](https://filuet-checkout-dev.azurewebsites.net/swagger/index.html) entity to store payment details. Payment details can be mandatory and optional depending on the country and the bank. To avoid any transaction payload issues it's recommended to populate as much as possible.

## Create transaction

To create a transaction, call 

 >`[POST] https://{baseUrl}/api/v1/payments/transaction/authorize`
> ##### body
>``` json
>{
>    "amount":
>    {
>        "value": 1,
>        "currency": "AZN"
>    }, 
>    "country": "AZ",
>    "type": "SMS", // SMS-Single message system, DMS- dual message system. Only SMS is supported so far
>    "description": "Test payment!",
>    "customerInfo": "naname"
>}
>```
> ##### response
>``` json
>{
>    "id": "3994de71-ae6d-4e89-0b55-08d96c83a130", // transaction unique id
>    "state": "pending",
>    "amount": {
>        "value": "1.00",
>        "currency": "AZN"
>    },
>    "country": "AZ",
>    "transactionType": "SMS",
>    "date": "2021-09-01T12:35:50.937952Z"
>}
>```

As this request supports idempotency for safely retrying request, append an idempotency key to the Headers and use the same key in the context of the current payment:

![image](https://user-images.githubusercontent.com/13364181/153592321-d358cedf-13ac-4ea2-88cb-d0d641cefeb7.png)

## Transaction states

There are 5 states of transaction:
- Pending
- Succeeded
- Declined
- Cancelled
- Refunded

When the response is received, use ```trancaction.id``` to [get payment link](/Filuet.Checkout/Filuet.Checkout-API/Payment-link).