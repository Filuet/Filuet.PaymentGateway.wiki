Filuet.Pay API generates a payment link or QR code by request depending on the [payment](/Filuet/Filuet.PaymentGateway/wiki/Payment) payload.

>`[GET] https://{apiUrl}/api/v1/payments/transaction/pay/{payment.id}`
> ##### response
>``` json
>{
>    "link": "https://{bank_payment_link}"
>}
>```

or

>`[GET] https://{apiUrl}/api/v1/payments/transaction/qr/{payment.id}`
> ##### response
![image](https://user-images.githubusercontent.com/13364181/153840397-24e39d8b-020f-47d2-ada2-cb82d450ff43.png)