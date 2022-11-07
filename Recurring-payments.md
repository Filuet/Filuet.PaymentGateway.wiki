Recurrent payments that are also known as payments by subscription provide an ability to perform regular money withdrawal from a payer's bank card without re-entering of card details and without participation of a payer for initiation the next payment.


<div style="background-color: #AFE9FF; border-left: 6px solid #2482A6; padding: 5px">
Recurrent payments always begin with the first (setup) payment which requires a payer's card details. It is necessarily needed to familiarize a card holder with the schedule and obtain his consent of direct withdrawal for later regular payments.
</div>

## Starting and Stopping Subscriptions
You can start recurrent payments at any time once a [setup payment](/Filuet.Checkout/Filuet.Checkout-API/Transaction) is done: at the same time, in a week, or in a month. There is the only one restriction: the interval between regular payments, as well as between the starting and the first regular payment, can not exceed one year.

To 
After the setup transaction was created user can create a subscription to recurrent payments. For that you have to add the next parameters:

>`[Post] https://{baseUrl}/api/v1/recurring/subscription`
> ##### body
>``` json
>{
>    "initialPaymentUid": "3994de71-ae6d-4e89-0b55-08d96c83a130", // setup transaction unique id
>    "customer": {
>        "identifier": "foo", // customer unique identifier in your system
>        "email": "foo@bar.baz",
>        "phone": "qux"
>    },
>    "description": "bar", // message to be displayed on the checkout page
>    "payment": {
>        "value": 1.0, // A regular payment amount
>        "currency": "RUB"
>    },
>    "transactionType": "SMS",
>    "startDate": "2022-11-08",  // Should be in the future
>    "timing": {
>        "interval": "day", // Possible values are: Day, Week, Month.
>        "period": 1, // Use in combination with an interval, 1 Month means once a month, and 2 Week means biweekly
>        "maxPeriods": 11 // [Optional] Maximum number of payments in a subscription. No limitation by default
>    }
>}
>```
> ##### response
>``` json
>{
>    "uid": "aa06797f-c927-4763-1803-08dac08e4060", // Subscription Uid
>    "customer": {
>        "identifier": "foo",
>        "email": "foo@bar.baz",
>        "phone": "qux"
>    },
>    "initialPaymentUid": "e7ef9084-040b-4466-8b35-08dac08e172f",
>    "paymentTokenUid": "3c745fea-fea1-4fb1-5ebc-08dac08e4044",
>    "description": "bar",
>    "amount": {
>        "value": 1.0,
>        "currency": "RUB"
>    },
>    "requireConfirmation": false,
>    "startDate": "2022-11-08T00:00:00+03:00",
>    "timing": {
>        "interval": "day",
>        "period": 1,
>        "maxPeriods": 11
>    },
>    "Created": "2022-11-07T10:08:17.595756+03:00"
>}
>```
