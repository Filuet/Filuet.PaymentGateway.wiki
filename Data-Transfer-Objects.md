# MoneyDto

``` json
{
 "value": number,
 "currency": string // ISO 4217 code, e.g. "USD"
}
```

##### example

``` json
{
 "value": 1.00,
 "currency": "USD"
}
```

# CustomerPayload

``` json
{
 "email": string, // mandatory
 "code": string, // mandatory
 "fullName": string, // optional
 "order": string, // optional
 "language": string // optional. ISO 639-1
}
```

##### example

``` json
{
 "email": "igor.gutsaev@filuet.com",
 "code": "792612345678",
 "fullName": "Foo Bar",
 "order": "USTST000123",
 "language": "RU"
}
```

# CustomerDto
``` json
{
 "identifier": string, // unique customer identifier in user's system
 "email": string,
 "phone": string
}
```

##### example

``` json
{
 "identifier": "foo",
 "email": "foo@bar.baz",
 "phone": "qux"
}
```

# TimingDto

``` json
{
 "interval": string, // day, week, month
 "period": number, // use in combination with an interval, 1 Month means once a month, and 2 Week means biweekly
 "maxPeriods": number // [Optional] maximum number of payments in a subscription. No limitation by default
}
```
##### example

``` json
{
 "interval": "day",
 "period": 1,
 "maxPeriods": 30
}
```

# RecurringPaymentsSubscriptionDto

``` json
{
 "uid": string, // subscription Id
 "state": string, // subscription state, possible values are: created, pending, active, completed, suspended, cancelled, deleted, rejected
 "customer": CustomerDto,
 "initialPaymentUid": string, // setup payment Id
 "paymentTokenUid": string, // payment token Id
 "description": string,
 "amount": MoneyDto,
 "requireConfirmation": bool, // if True, payments are made using a two-stage protocol
 "startDate": datetime, // date and time of the first payment according to the plan in UTC format
 "timing": TimingDto, // time plan of the subscription
 "created": datetime // date and time the subscription was created
}
```
