**Request Url: /apis/booking/update?BookingId={BookingId}**

* `BookingId` is the booking id of the booking you want to update.  It is an integer.

* Method `POST`

* Content-Type `application/json`

* Payload

1. Specify `"Guest Notes"` in request payload to update existing booking

```json
{
  "GuestNotes": "guest notes"
}
```

_Response:_

```json
{
  Status Code: 200
  "Booking has been updated"
}
```