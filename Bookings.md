**Request Url: /apis/bookings?size=15=1&index=1&term=&bookingstatus=3&propertyids=&repid=&balancestatus=&taskstatus=-1&orderDateFrom=&orderDateTo=&checkinfrom=&checkinto=&IncludeBookingTags=&LocationId=&ExcludeBookingTags=&Sort=CreateDate&SortDirection=desc&modifiedTimeFrom=2015-12-05&modifiedTimeTo=2016-12-05**

* `Sort` can be CreateDate,CheckIn.
* `SortDirection` can be asc,desc.

* `BookingStatus` 
+ 1 Blockout
+ 2 Provisional
+ 3 Booking
+ 4 Cancelled
+ 5 Owner Booking 


_Response:_

```json

{
	"TotalHits": 23,
	"Items": [ {
		"BookingId": 3352,
		"OrderTime": "2015-12-29T08:08:00.0000000Z",
		"ModifiedTime": "2016-01-15T01:52:39.2530000Z",
		"CheckIn": "2016-01-01",
		"CheckOut": "2016-01-09",
		"Country": "GB",
		"RenterTotal": 500.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Apartment", "Penthouse Duplex"],
		"RatePerDay": 62.50,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": [{
			"Id": 1,
			"Name": "Family"
		}],
                "ContactID": 123,
		"CustomerName": "Mr Ronglin Chen",
		"Adults": 1,
		"Children": 0,
		"Infants": 0,
		"Pets": 0,
		"BookingStatusId": 3,
                "Guests":[{
                        "Name":"iPro Test",
                        "Age":"25",
                        "Passport":"1234566",
                        "Email":"iprotest@ipro-software.com",
                        "Mobile":"123456789"
                     },
                     {
                        "Name":"iPro Test",
                        "Age":"25",
                        "Passport":"1234566",
                        "Email":"iprotest@ipro-software.com",
                        "Mobile":"123456789"
                     }
                ],
                "HolidayExtrasOrdered":[{
                        "Name":"Extras 1",
                        "Qty":1,
                        "Price":95.00
                     },
                     {
                        "Name":"Extra 2",
                        "Qty":2,
                        "Price":30.00
                     }
               ]
	}]
}

```