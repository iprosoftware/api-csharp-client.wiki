**Request Url: /apis/booking/update?BookingId={BookingId}**

* `BookingId` is the booking id of the booking you want to update.  It is an integer.

* Method `POST`

* Content-Type `application/json`

* Payload

1. Specify `"Guest Notes"` in request payload to update existing booking (Guest Notes field)
2. Specify `"House Keeper Notes"` in request payload to update existing booking (House keeper notes field)
3. Specify `"Internal Notes"` in request payload to update existing booking (Private Internal Notes field)

```json
{
  "GuestNotes": "guest notes",
  "HouseKeeperNotes": "house keeper notes",
  "InternalNotes": "internal notes"
}
```

_Response:_

```json
{
  Status Code: 200
  "Booking has been updated"
}
```