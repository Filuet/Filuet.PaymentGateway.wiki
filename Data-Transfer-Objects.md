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
 "email": "igor.gutsaev@filuet.com",
 "code": "792612345678",
 "fullName": "Foo Bar",
 "order": "USTST000123",
 "language": "RU"
```
