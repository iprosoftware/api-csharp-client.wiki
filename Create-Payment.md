**Request Url: /apis/payments**

_Request Body:_

```
Amount=200&BookingId=4354&Charges=10&Currency=€&Comments=Test from iPro&PaymentMethod=PayPal&PaymentScheduleIds=1,2&PaymentDate=2015-08-22&Status=1&PropertyId=,BalanceDueDate==2015-09-22
```

_Response:_

```json
{
  "Success": true,
  "PaymentId": 1207
}
```