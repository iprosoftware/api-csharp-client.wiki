_Request:_

* Url `/apis/reviews`

* Method `POST`

* Content-Type `application/json`

* Payload
```json
{
  "PropertyId": 8849,
  "Rating": 5,
  "ReviewTitle": "test review title",
  "ReviewDescription": "This is a test review content",
  "ReviewerName": "John Wang",
  "ManagementComments": null,
  "IsApproved": false
}
```

_Response:_

* Content-Type `application/json`

* Payload

```json
{
  "Success": true,
  "ReviewId": 43139,
}
```

_Error Response:_

* Content-Type `application/json`

* Payload

```json
{
  "Success": false,
  "Message": "..."
}
```
