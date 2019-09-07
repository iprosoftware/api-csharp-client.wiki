_Request:_

* Url `/apis/property/{propertyid}/complaints`

* Parameter `propertyid` is the property id, it is integer

* Method `GET`

_Response:_

```json
[
  {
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