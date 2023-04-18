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
      "DateTime": "2023-03-30T12:46:42.1470000Z",
      "Category": "Deposit Paid Confirmation",
      "Subject": "Booking Confirmation Casa Felix",
      "FileUrl": "/apis/booking/5912/confirmations/105696/pdf",
      "Attachment": "/apis/booking/42833/confirmations/236215/attachment"
    },
    {
      "DateTime": "2023-03-30T12:46:42.1470000Z",
      "Category": "Balance Paid Confirmation",
      "Subject": "Booking Confirmation Casa Felix",
      "FileUrl": "/apis/booking/5912/confirmations/105697/pdf",
      "Attachment": ""
    }
  ]
}
```
