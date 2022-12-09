Recurring payments that are also known as payments by subscription provide an ability to perform regular money withdrawal from a payer's bank card without re-entering of card details and without participation of a payer for initiation the next payment.

Recurrent payments always begin with the first (setup) payment which requires a payer's card details. It is necessarily needed to familiarize a card holder with the schedule and obtain his consent of direct withdrawal for later regular payments.

## Initiate a new subscription
You can start recurring payments at any time once a [setup payment](/Filuet.Checkout/Filuet.Checkout-API/Transaction) is done: at the same time, in a week, or in a month. There is the only one restriction: the interval between regular payments, as well as between the starting and the first regular payment, can not exceed one year.

When [setup transaction](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Transaction) is done, user can create a subscription to recurrent payments.

`[Post] https://{baseUrl}/api/v1/recurring/subscription`

For that you have to add the next parameters:

### Examples
<details><summary>Daily payment, 10 payments to charge</summary>
<p>

##### body
``` json
{
    "initialPaymentUid": "3994de71-ae6d-4e89-0b55-08d96c83a130", // setup payment id
    "customer": {
        "identifier": "foo", // customer unique identifier in your system
        "email": "foo@bar.baz",
        "phone": "qux"
    },
    "description": "bar", // message to be displayed on the checkout page
    "payment": {
        "value": 1.0, // regular payment amount
        "currency": "RUB"
    },
    "startDate": "2022-11-08",  // should be in the future
    "timing": {
        "interval": "day", // possible values are: day, week, month.
        "period": 1, // use in combination with an interval, 1 Month means once a month, and 2 Week means biweekly
        "maxPeriods": 10 // [Optional] maximum number of payments in a subscription. No limitation by default
    }
}
```
##### response
``` json
{
    "uid": "aa06797f-c927-4763-1803-08dac08e4060", // subscription Id
    "customer": {
        "identifier": "foo",
        "email": "foo@bar.baz",
        "phone": "qux"
    },
    "initialPaymentUid": "e7ef9084-040b-4466-8b35-08dac08e172f",
    "paymentTokenUid": "3c745fea-fea1-4fb1-5ebc-08dac08e4044",
    "description": "bar",
    "amount": {
        "value": 1.0,
        "currency": "RUB"
    },
    "requireConfirmation": false,
    "startDate": "2022-11-08T00:00:00+03:00",
    "timing": {
        "interval": "day",
        "period": 1,
        "maxPeriods": 11
    },
    "Created": "2022-11-07T10:08:17.595756+03:00"
}
```
</p></details>

<details><summary>Monthly payment / unlimited in duration</summary>
<p>

##### body
``` json
{
    "initialPaymentUid": "531d3f82-6cd0-46ff-03af-08dad9ebc3e8", // setup payment id
    "customer": {
        "identifier": "foo",
        "email": "foo@bar.baz",
        "phone": "qux"
    },
    "description": "bar",
    "payment": {
        "value": 100.0,
        "currency": "RUB"
    },
    "startDate": "2022-12-10",
    "timing": {
        "interval": "month", // possible values are: day, week, month.
        "period": 1
    }
}
```

</p>
</details>

## Cancel subscription

To cancel subscription send the request below with subscription Id as argument:

`[Post] https://{baseUrl}/api/v1/recurring/subscription/cancel/{subscriptionUid}`

## Notifications

### On changes in subscription settings
The API pushes callback if any changes in subscription. The [RecurringPaymentsSubscriptionDto](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#recurringpaymentssubscriptiondto) is sent to the user side endpoint:

`[Post] https://{callbackUrl}/subscription`

<details><summary>Example</summary>
<p>

``` json
{
   "uid":"69138f00-595d-4874-e0da-08dad9c189b7",
   "state":"active",
   "customer":{
      "identifier":"foo",
      "email":"foo@bar.baz",
      "phone":"qux"
   },
   "initialPaymentUid":"309e5a1d-3b15-4585-72e2-08dad9bf85a0",
   "paymentTokenUid":"d710ac4b-cbae-4cc5-337a-08dad9c1899b",
   "description":"foo upd 3",
   "amount":{
      "value":1.5,
      "currency":"RUB"
   },
   "requireConfirmation":false,
   "startDate":"2022-12-10T00:00:00+03:00",
   "timing":{
      "interval":"day",
      "period":1,
      "maxPeriods":3
   },
   "created":"2022-12-09T11:44:37.399+03:00"
}
```

</p>
</details>

### On payment charge

The API fires [callback](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Callback-and-redirection#callback) on setup payment and recurring payments

## View subscription

API provides user with subscription details as [RecurringPaymentsSubscriptionDto](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#recurringpaymentssubscriptiondto):

`[Get] https://{baseUrl}/api/v1/recurring/subscription/{subscriptionUid}`

<details><summary>Example</summary>
<p>

``` json
{
    "uid": "e9761e35-380f-469a-66cd-08dad9ed96c4",
    "state": "active",
    "customer": {
        "identifier": "foo",
        "email": "foo@bar.baz",
        "phone": "qux"
    },
    "initialPaymentUid": "531d3f82-6cd0-46ff-03af-08dad9ebc3e8",
    "paymentTokenUid": "437aabc8-0a81-4429-bfcc-08dad9ed96a6",
    "description": "bar",
    "amount": {
        "value": 1.00,
        "currency": "RUB"
    },
    "requireConfirmation": false,
    "startDate": "2022-12-10T00:00:00+03:00",
    "timing": {
        "interval": "day",
        "period": 1,
        "maxPeriods": 30
    },
    "created": "2022-12-09T16:59:28.626+03:00"
}
```

</p>
</details>

App payments made in the subscription as list of [PaymentDto](https://github.com/Filuet/Filuet.PaymentGateway/wiki/Data-Transfer-Objects#paymentdto):

`[Get] https://{baseUrl}/api/v1/recurring/subscription/payments/{subscriptionUid}`

<details><summary>Example</summary>
<p>

``` json
[
 {
  "id": "531d3f82-6cd0-46ff-03af-08dad9ebc3e8",
  "state": "approved",
  "amount": {
   "value": 3.00,
   "currency": "RUB"
  },
  "country": "RU",
  "transactionType": "SMS",
  "date": "2022-11-05T13:46:25.363"
 },
 {
  "id": "ea8c3015-4705-4eac-bc3d-3961bce7ec3d",
  "state": "approved",
  "amount": {
   "value": 3.00,
   "currency": "RUB"
  },
  "country": "RU",
  "transactionType": "SMS",
  "date": "2022-11-06T21:00:04.363"
 }
]
```

</p>
</details>
