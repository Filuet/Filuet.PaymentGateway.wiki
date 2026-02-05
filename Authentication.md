The system is for the use of authenticated users only.<br>
Call the request below to get Bearer token. The token's validity is for 3 hours:

`[Post] https://{apiUrl}/api/v1/authentication/login`
 ##### body
``` json
{
    "username": "foo",
    "password": "bar"
}
```
 ##### response
``` json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR...",
    "expiration": "2021-09-05T16:32:25.8465464+00:00"
}
```

Apply this token to further requests e.g.

```
curl --request GET \
  --url 'https://{baseUrl}/api/v1/authentication/myroles' \
  --header 'Authorization: Bearer $BEARER_TOKEN'
```
To request Filuet.Pay API, you must pass the received JWT token:

![image](https://user-images.githubusercontent.com/13364181/153578162-64408fec-8aae-4b3e-9368-9e2613c8152e.png)

[Read more](https://documenter.getpostman.com/view/33984706/2sBXc7L4mM#9e269354-034b-4f30-8e37-e5ffb1c71686) about authentication

