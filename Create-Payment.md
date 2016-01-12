**Request Url: /apis/payments**

_Request Body:_

```
Amount=200&BookingId=4354&Charges=10&Currency=€&Comments=Test from iPro&PaymentCategoryId=1&PaymentMethod=PayPal&PaymentTypeId=2&PaymentDate=2015-08-22&Status=1&PropertyId=
```

_Response:_

```json
{
  "Success": true,
  "PaymentId": 1207
}
```