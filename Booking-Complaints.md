_Request:_

* Url `/apis/booking/{bookingid}/complaints?index=1&size=15`

* Parameter `bookingid` is the booking id, it is integer

* Method `GET`

_Response:_

```json
{
  "BookingId": 1234,
  "TotalCount": 2,
  "TotalPages": 1,
  "Items": [
    {
      "BookingId": 1234,
      "PropertyId": 8848,
      "PropertyName": "Casa Jade",
      "LeadGuestName": "Rulee Chen",
      "ComplaintCategory": "Cleanliness",
      "ComplaintNotes": "The property was filthy on arrival",
      "ComplaintConclusion": "Agreed a £200 refund",
      "CompensationAmount": 200,
      "CompensationOwnerAmount": 200,
      "CurrencySymbol": "£"
    },
    {
      "BookingId": 1234,
      "PropertyId": 8848,
      "PropertyName": "Casa Jade",
      "LeadGuestName": "Rulee Chen",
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
* `PropertyId` Unique iPro Property Reference
* `PropertyName` Property Name from the Map Field
* `LeadGuestName` Lead Guest name on the booking
* `BookingId` Unique BookingID
* `ComplaintCategory` Category of complaints set within the iPro system
* `ComplaintNotes` Details of the complaint
* `ComplaintConclusion` What has been agreed to satisfy the complaint
* `CompensationAmount` How much if anything was refunded to the customer / guest
* `CompensationOwnerAmount` How much was agreed with the owner of the property for them to pay to the agency
* `CurrencySymbol` Currency symbol for the amounts
