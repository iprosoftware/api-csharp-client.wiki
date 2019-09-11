_Request:_

* Url `apis/property/{propertyid}/reports/{reporttype}?index=1&size=15&checkindate={checkInDate}&checkoutdate={checkOutDate}&bookeddatestart={bookedDateStart}&bookeddateend={bookedDateEnd}&bookingtagid={bookingTagId}`

* `propertyId` `required` integer type

* `reporttype` `required` only support `1` for now

* `index` `optional` integer type, start from 1.

* `size` `optional` integer type, page size default to 15 if not specified.

* `bookingTagId` `optional` integer type

* `checkInDate` `optional` string type, such as "2019-09-12"

* `checkOutDate` `optional` string type, such as "2019-09-12"

* `bookedDateStart` `optional` string type, such as "2019-09-12"

* `bookedDateEnd` `optional` string type, such as "2019-09-12"

* Method `GET`

_Response:_

```json
{
  "TotalCount": 2,
  "TotalPages": 1,
  "Items": [
    {
      "PropertyId": 8849,
      "CurrencySymbol": "£",
      "AverageRating": "4.9/5",
      "NoOfComplaints": 20,
      "Income": 34340,
      "QTYBookings": {
        "AgencyBookings": 15,
        "OwnerBookings": 3,
        "BlockOuts": 2
      },
      "NoNightsBooked": {
        "AgencyBookings": 100,
        "OwnerBookings": 20,
        "BlockOuts": 4
      },
      "BookingValuesCurrentYear": {
        "January": 3000,
        "February": 5000,
        "March": 2000,
        "April": 4000,
        "May": 4000,
        "June": 5000,
        "July": 7000,
        "August": 3000,
        "September": 2340
      },
      "TypeOfBooking": {
        "Family": 10,
        "Adults Only": 5,
        "Multi Generational": 2,
        "Holiday": 1,
        "Special Occasion": 10,
        "Couples Retreat": 2,
        "New Guests": 10,
        "Repeat Guests": 10,
        "With A Dog": 10,
        "Without A Dog": 10,
        "Booking Within 7 Days": 10,
        "Booking Starts Within 8 - 30 Days": 10,
        "Booking Starts Within 31 - 60 Days": 10,
        "Booking Starts Within 61 - 90 Days": 10,
        "Booking Starts Within 91 - 180 Days": 10,
        "Booking Starts Within 181 - 365 Days": 10,
        "Booking Starts after 366 Days": 10
      }
    },
    {
      "PropertyId": 8849,
      "CurrencySymbol": "£",
      "AverageRating": "4.9/5",
      "NoOfComplaints": 20,
      "Income": 34340,
      "QTYBookings": {
        "AgencyBookings": 15,
        "OwnerBookings": 3,
        "BlockOuts": 2
      },
      "NoNightsBooked": {
        "AgencyBookings": 100,
        "OwnerBookings": 20,
        "BlockOuts": 4
      },
      "BookingValuesCurrentYear": {
        "January": 3000,
        "February": 5000,
        "March": 2000,
        "April": 4000,
        "May": 4000,
        "June": 5000,
        "July": 7000,
        "August": 3000,
        "September": 2340
      },
      "TypeOfBooking": {
        "Family": 10,
        "Adults Only": 5,
        "Multi Generational": 2,
        "Holiday": 1,
        "Special Occasion": 10,
        "Couples Retreat": 2,
        "New Guests": 10,
        "Repeat Guests": 10,
        "With A Dog": 10,
        "Without A Dog": 10,
        "Booking Within 7 Days": 10,
        "Booking Starts Within 8 - 30 Days": 10,
        "Booking Starts Within 31 - 60 Days": 10,
        "Booking Starts Within 61 - 90 Days": 10,
        "Booking Starts Within 91 - 180 Days": 10,
        "Booking Starts Within 181 - 365 Days": 10,
        "Booking Starts after 366 Days": 10
      }
    }
  ]
}
```
