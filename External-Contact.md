Request Url: /apis/externalcontactID?contactId=&bookingId=

params:
* contactId - id of contact in iPro system;
* bookingId - id of booking in iPro system;
* if no contactId or bookingId is specified it will return all contacts

_Response:_
```json
[
{"Id":"1","Title":"Mr","FirstName":"iPro","LastName":"Test","ExternalID":"123"},
{"Id":"2","Title":"Mr","FirstName":"iPro","LastName":"Test","ExternalID":"124"},
{"Id":"3","Title":"Mr","FirstName":"iPro","LastName":"Test","ExternalID":"125"}
]
```