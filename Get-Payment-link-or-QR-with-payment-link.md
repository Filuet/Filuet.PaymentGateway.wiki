Filuet.Checkout API generates a payment link or QR code by request depending on the [transaction](/Filuet/Filuet.PaymentGateway/wiki/Transaction) payload.

>`[GET] https://{baseUrl}/api/v1/payments/transaction/pay/{transaction.id}`
> ##### response
>``` json
>{
>    "link": "https://{bank_payment_link}"
>}
>```

or

>`[GET] https://{baseUrl}/api/v1/payments/transaction/qr/{transaction.id}`
> ##### response
![image](https://user-images.githubusercontent.com/13364181/153840397-24e39d8b-020f-47d2-ada2-cb82d450ff43.png)