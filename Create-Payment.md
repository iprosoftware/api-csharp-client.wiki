**Request Url: /apis/payments**

_Request Body:_

```
Amount=200&BookingId=4354&Charges=10&Currency=€&Comments=Test from iPro&PaymentMethod=PayPal&PaymentScheduleIds[0]=2&PaymentScheduleIds[1]=23&PaymentDate=2015-08-22&Status=1&PropertyId=
```

_Response:_

```json
{
  "Success": true,
  "PaymentId": 1207
}
```