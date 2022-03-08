**Request Url: /apis/property/{propertyId}/blockouts?checkin={from-date}&checkout={to-date}**

* `propertyId` is the property id, it is integer.
* `from-date` and `to-date` specify the date range to search for blockouts.  Dates are formatted as yyyy-mm-dd.

_Response if blockouts are found:_
```json
[
    {
        "ID": "13773",
        "CheckIn": "2020-09-18",
        "CheckOut": "2020-09-25",
        "PropertyID": "8988",
        "Comments": null,
        "ImportedFromiCal": "No",
        "ImportedFromChannel": "No"
    },
    {
        "ID": "13779",
        "CheckIn": "2020-11-14",
        "CheckOut": "2020-11-21",
        "PropertyID": "8988",
        "Comments": null,
        "ImportedFromiCal": "No",
        "ImportedFromChannel": "No"
    }
]
```

_Response if blockouts are *NOT* found:
```
"No blockouts found for property {propertyID}"
```
