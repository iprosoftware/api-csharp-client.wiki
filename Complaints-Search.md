_Request:_

* Url `/apis/complaints/search?index=1&size=15&bookingid={bookingid}&contactid={contactid}&propertyid={propertyid}`

* Query `index` `optional` integer type, start from 1.

* Query `size` `optional` integer type, page size default to 15 if not specified.

* Query `bookingid` `optional` integer type

* Query `contactid` `optional` integer type

* Query `propertyid` `optional` integer type

* Method `GET`

_Response:_

```json
{
  "TotalHits": 2,
  "Items": [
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
}
```