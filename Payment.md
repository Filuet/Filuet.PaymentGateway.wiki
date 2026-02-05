**Payment** in the paradigm of Filuet.Pay (FP) is a link to a real bank transaction. This means that when you create a payment in FP, you are not initiating a real payment transaction. In this step, you simply provide the payment parameters to FP. The real payment transaction will only be created when you [generate a payment link or a payment QR code](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Get-Payment-link-or-QR-with-payment-link). Only at this stage will our system determine the appropriate payment service according to the request.

## Begin transaction

`[POST] https://{apiUrl}/api/v1.1/payments/transaction/authorize`

### Parameters

| Parameter  | Type | Use | Description |
| ------------- | ------------- | ------------- | ------------- |
| amount  | [MoneyDto](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#moneydto) | mandatory | Payment amount |
| country | string | mandatory  | ISO 3166-1 Alpha-2 code of country in which payment is to be charged |
| type | string | optional | ``` SMS/DMS``` <br>Charge type- SMS for 1-step payment or DMS for 2-step payment.<br>'SMS' is the default |
| description | string | mandatory | Message to show on the checkout page |
| customerInfo | [CustomerPayload](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#customerpayload) | mandatory | Payer data for identification |
| provider | string | optional | Payment provider identifier (some countries have more than one) |
| profile | string | optional | Merchant profile identifier (you may more than one Merchant Profiles on demand) |
| chargeType | string | optional| ``` onetime/initialrecurring ```<br>'onetime' is the default.<br>'initialrecurring' to start recurring payments subscription|

### Examples
<details><summary>1-step (a.k.a. single message system) payment</summary>
<p>

##### body
``` json
{
   "amount":{
      "value":1.00,
      "currency":"USD"
   },
   "country":"KH",
   "customerInfo":{
      "email":"igor.gutsaev@filuet.ru",
      "code":"7918180560",
      "fullName":"Foo Bar",
      "order":"KH000001014"
   },
   "description":"KH order"
}
```

##### response
``` json
{
    "id": "3994de71-ae6d-4e89-0b55-08d96c83a130", // transaction unique id
    "state": "pending",
    "amount": {
        "value": "1.00",
        "currency": "USD"
    },
    "country": "KH",
    "transactionType": "SMS",
    "date": "2021-09-01T12:35:50.937952Z"
}
```
</p>
</details>

<details><summary>Initial payment of a recurring series</summary>
<p>

##### body
``` json
{
   "amount":{
      "value": 1,
      "currency": "RUB"
   },
   "country": "RU",
   "customerInfo":{
      "email": "igor.gutsaev@filuet.com",
      "code": "7918180560",
      "fullName": "Foo Bar",
      "order": "RUZG00000002"
   },
   "description": "foo order",
   "provider": "CloudPayments",
   "chargeType": "initialrecurring"
}
```

##### response
``` json
{
    "id": "982f023f-c1fb-408d-c339-08dac0a95d8d",
    "state": "pending",
    "amount": {
        "value": 1,
        "currency": "RUB"
    },
    "country": "RU",
    "transactionType": "SMS",
    "date": "2022-11-07T10:18:07.7910965Z"
}
```
</p>
</details>

As this request supports idempotency for safely retrying request, append an idempotency key to the Headers and use the same key in the context of the current payment:

![image](https://user-images.githubusercontent.com/13364181/153592321-d358cedf-13ac-4ea2-88cb-d0d641cefeb7.png)

## Transaction statuses

|Status|Description|
|--|--|
|**pending**|Created and awaiting payment|
|**approved**|Money deducted|
|**declined**|Bank declined transaction|
|**cancelled**|Cancelled by customer|
|**refunded**|Payment is fully or partially refunded|
|**expired**|The waiting time for payment has expired|
|**reserved**|funds reserved and awaiting to be captured (two-step payments)|
|**reversed**|funds reservation withdrawn (two-step payments)|

## Payment methods

Indicates which payment option was selected during payment process as most payment system providers offer more than 1: Credit Card/Wire payment/QR...

|Method|Description|
|--|--|
|Card|Electronic funds transfer with CC|
|Wire|WIRE bank transfers|
|UPI|UPI method (in India)|
|UPI QR|UPI QR (in India)]
|Netbank|Netbanking|
|Unknown|Payment provider doesn't share payment method|
|Mobile|Mobile payments|
|Wallet|Virtual wallet|