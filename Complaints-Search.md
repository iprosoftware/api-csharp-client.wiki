_Request:_

* Url `/apis/complaints/search?bookingid=1234&contactid=1234&propertyid=1234`

* Parameter `bookingid` `optional` integer type

* Parameter `contactid` `optional` integer type

* Parameter `propertyid` `optional` integer type

* Method `GET`

_Response:_

```json
[
  {
    "BookingId": 1234,
    "ContactId": 1234,
    "PropertyId": 1234,
    "ComplaintCategory": "Cleanliness",
    "ComplaintNotes": "The property was filthy on arrival",
    "ComplaintConclusion": "Agreed a £200 refund",
    "CompensationAmount": 200,
    "CompensationOwnerAmount": 200,
    "CurrencySymbol": "£"
  }
]
```