_Request:_

* Url `/apis/contact/{contactid}/complaints`

* Parameter `contactid` is the contact id, it is integer

* Method `GET`

_Response:_

```json
[
  {
    "ContactId": 1234,
    "ComplaintCategory": "Cleanliness",
    "ComplaintNotes": "The property was filthy on arrival",
    "ComplaintConclusion": "Agreed a £200 refund",
    "CompensationAmount": 200,
    "CompensationOwnerAmount": 200,
    "CurrencySymbol": "£"
  }
]
```