**Request Url: /apis/bookings?size=15=1&index=1&term=&bookingstatus=3&propertyid=&repid=&balancestatus=&taskstatus=-1&orderDateFrom=&orderDateTo=&checkinfrom=&checkinto=&IncludeBookingTags=&LocationId=&ExcludeBookingTags=&Sort=CreateDate&SortDirection=desc**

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
                "CustomerName":"Mr Ronglin Chen",
                "Adults":1,
                "Children":0,
                "Infants":0,
                "Pets":0,
                "BookingStatusId":3
	}]
}

```