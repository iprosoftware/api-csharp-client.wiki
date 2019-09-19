_Request:_

* Url `/apis/booking/{bookingid}/letters`

* Parameter `bookingid` is the booking id, it is integer

* Method `GET`

_Response:_

```json
{
  "BookingId": 8848,
  "Items": [
    {
      "Category": "DepositPaidConfirmation",
      "FileUrl": "https://secure.perfectstays.co.uk/app/confirmations/8848/DepositPaidConfirmation/20190920030623.pdf"
    },
    {
      "Category": "BalancePaidConfirmation",
      "FileUrl": "https://secure.perfectstays.co.uk/app/confirmations/8848/BalancePaidConfirmation/20190920033516.pdf"
    }
  ]
}
```
