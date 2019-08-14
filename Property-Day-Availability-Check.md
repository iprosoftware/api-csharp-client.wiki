**Request Url: /apis/property/dayavailabilitycheck?lastUpdated={time}**

* `lastUpdated` is the time in minutes.

Returns a list of properties where the availability has been recently updated.  If a booking or blockout has been created or removed within the number of minutes specified then the property id will be included in the list.

_Response:_

```json
[
    {"PropertyIDs":[7858,7864,7902]}
]
```