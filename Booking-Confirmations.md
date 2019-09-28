_Request:_

* Url `/apis/booking/{bookingid}/confirmations?index=1&size=15`

* Parameter `bookingid` is the booking id, it is integer

* Method `GET`

_Response:_

```json
{
  "BookingId": 6632,
  "TotalCount": 2,
  "TotalPages": 1,
  "Items": [
    {
      "Category": "Deposit Paid Confirmation",
      "Subject": "Booking Confirmation Casa Felix",
      "FileUrl": "/letters/6632/8758/143786.pdf"
    },
    {
      "Category": "Balance Paid Confirmation",
      "Subject": "Booking Confirmation Casa Felix",
      "FileUrl": "https://secure.perfectstays.co.uk/letters/6632/11920/143787.pdf"
    }
  ]
}
```
