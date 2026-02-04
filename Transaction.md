**Transaction** is an internal [Filuet.Checkout API](https://filuet-checkout-dev.azurewebsites.net/swagger/index.html) entity to store payment details. Payment details can be mandatory and optional depending on the country and the bank. To avoid any transaction payload issues it's recommended to populate as much as possible.

## Begin transaction

`[POST] https://{baseUrl}/api/v1.1/payments/transaction/authorize`

### Parameters

| Parameter  | Type | Use | Description |
| ------------- | ------------- | ------------- | ------------- |
| amount  | [MoneyDto](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#moneydto) | mandatory | Payment amount |
| country | string | mandatory  | ISO 3166-1 Alpha-2 code of country in which payment is to be charged |
| type | string | optional | ``` SMS/DMS``` <br>Charge type- single-message-system or dual-message-system.<br>'SMS' by default |
| description | string | mandatory | Message to show on the checkout page |
| customerInfo | [CustomerPayload](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#customerpayload) | mandatory | Buyer data for identification |
| provider | string | optional | Payment prodider identifier (some countries have more than one) |
| profile | string | optional | Merchant profile identifier (you may more than one Merchant Profiles on demand) |
| chargeType | string | optional| ``` onetime/initialrecurring ```<br>'onetime' by default.<br>'initialrecurring' to start recurring payments subscription|

### Examples
<details><summary>SMS (single message system) payment</summary>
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
|**Pending**|Created and awaiting payment|
|**Approved**|Money deducted|
|**Declined**|Bank declined transaction|
|**Cancelled**|Cancelled by customer|
|**Refunded**|Payment is fully or partially refunded|
|**Expired**|The waiting time for payment has expired|
|**Reserved**|funds reserved and awaiting to be captured (two-step payments)|
|**Reversed**|funds reservation withdrawn (two-step payments)|

When the response is received, use ```trancaction.id``` to [get payment link](/Filuet.PaymentGateway/Filuet.Checkout-API/Payment-link).