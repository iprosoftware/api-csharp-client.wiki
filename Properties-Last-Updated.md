**Request Url: /apis/properties/lastupdated?lastUpdated={time}**

* `lastUpdated` is the time in minutes.

Returns a list of properties where the property details have been recently updated.  The list will show if either the property details or rates have been updated in the number of minutes specified.

_Response:_

```json
[
    {"PropertyId":7858,"Details":{"Rates":"No","PropertyDetails":"Yes"}},
    {"PropertyId":7864,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}},
    {"PropertyId":7902,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}}
]
```