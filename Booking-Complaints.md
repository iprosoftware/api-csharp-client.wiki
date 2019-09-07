_Request:_

* Url `/apis/booking/{bookingid}/complaints`

* Parameter `bookingid` is the booking id, it is integer

* Method `GET`

_Response:_

```json
[
  {
    "BookingId": 1234,
    "ComplaintCategory": "Cleanliness",
    "ComplaintNotes": "The property was filthy on arrival",
    "ComplaintConclusion": "Agreed a £200 refund",
    "CompensationAmount": 200,
    "CompensationOwnerAmount": 200,
    "CurrencySymbol": "£"
  }
]
```