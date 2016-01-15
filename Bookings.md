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
	"Items": [{
		"BookingId": 3354,
		"OrderTime": "2015-12-31T09:53:00.0000000Z",
		"ModifiedTime": "2016-01-07T03:16:07.0170000Z",
		"CheckIn": "2016-03-01",
		"CheckOut": "2016-03-08",
		"Country": "GB",
		"RenterTotal": 4705.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 672.14,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3353,
		"OrderTime": "2015-12-31T09:44:27.1430000Z",
		"ModifiedTime": "2015-12-31T09:44:27.1470000Z",
		"CheckIn": "2016-01-01",
		"CheckOut": "2016-01-08",
		"Country": "GB",
		"RenterTotal": 1030.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 147.14,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3352,
		"OrderTime": "2015-12-29T08:08:00.0000000Z",
		"ModifiedTime": "2016-01-15T01:52:39.2530000Z",
		"CheckIn": "2016-01-01",
		"CheckOut": "2016-01-09",
		"Country": "",
		"RenterTotal": 500.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Apartment", "Penthouse Duplex"],
		"RatePerDay": 62.50,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": [{
			"Id": 1,
			"Name": "Family"
		}]
	}, {
		"BookingId": 3351,
		"OrderTime": "2015-12-18T09:35:13.9100000Z",
		"ModifiedTime": "2015-12-18T09:35:13.9100000Z",
		"CheckIn": "2016-02-20",
		"CheckOut": "2016-02-27",
		"Country": "",
		"RenterTotal": 4680.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 668.57,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3350,
		"OrderTime": "2015-12-18T09:29:33.9530000Z",
		"ModifiedTime": "2015-12-18T09:29:33.9530000Z",
		"CheckIn": "2016-02-13",
		"CheckOut": "2016-02-20",
		"Country": "GB",
		"RenterTotal": 4685.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 669.29,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3349,
		"OrderTime": "2015-12-18T09:07:46.8700000Z",
		"ModifiedTime": "2015-12-18T09:07:46.8700000Z",
		"CheckIn": "2016-02-01",
		"CheckOut": "2016-02-13",
		"Country": "GB",
		"RenterTotal": 8010.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 667.50,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3348,
		"OrderTime": "2015-12-18T08:10:52.2770000Z",
		"ModifiedTime": "2015-12-18T08:10:52.2770000Z",
		"CheckIn": "2016-01-23",
		"CheckOut": "2016-01-30",
		"Country": "GB",
		"RenterTotal": 4685.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 669.29,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3347,
		"OrderTime": "2015-12-18T08:08:54.2270000Z",
		"ModifiedTime": "2015-12-18T08:08:54.2300000Z",
		"CheckIn": "2016-01-16",
		"CheckOut": "2016-01-23",
		"Country": "GB",
		"RenterTotal": 4685.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 669.29,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 3346,
		"OrderTime": "2015-12-18T07:44:00.0000000Z",
		"ModifiedTime": "2015-12-18T08:03:46.5370000Z",
		"CheckIn": "2016-01-09",
		"CheckOut": "2016-01-16",
		"Country": "GB",
		"RenterTotal": 4685.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 669.29,
		"Status": "Active",
		"Source": "Airbnb",
		"BookingTags": []
	}, {
		"BookingId": 2310,
		"OrderTime": "2015-10-23T03:34:34.2770000Z",
		"ModifiedTime": "2015-10-23T03:34:34.2770000Z",
		"CheckIn": "2016-02-06",
		"CheckOut": "2016-04-30",
		"Country": "",
		"RenterTotal": 3525.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Cottage"],
		"RatePerDay": 41.96,
		"Status": "Active",
		"Source": "Holiday Rentals",
		"BookingTags": []
	}, {
		"BookingId": 2309,
		"OrderTime": "2015-10-21T07:16:35.2030000Z",
		"ModifiedTime": "2015-10-21T07:16:35.2030000Z",
		"CheckIn": "2016-01-25",
		"CheckOut": "2016-02-01",
		"Country": "GB",
		"RenterTotal": 0.00,
		"BookingFee": 0.00,
		"PropertyTypes": ["Villa", "Town House"],
		"RatePerDay": 0.00,
		"Status": "Active",
		"Source": "Owner Booking",
		"BookingTags": [{
			"Id": 8,
			"Name": "Owner Booking"
		}]
	}, {
		"BookingId": 2300,
		"OrderTime": "2015-10-13T07:44:56.6730000Z",
		"ModifiedTime": "2015-10-13T07:44:56.7200000Z",
		"CheckIn": "2016-01-18",
		"CheckOut": "2016-01-25",
		"Country": "GB",
		"RenterTotal": 0.00,
		"BookingFee": 0.00,
		"PropertyTypes": ["Villa", "Town House"],
		"RatePerDay": 0.00,
		"Status": "Active",
		"Source": "Owner Booking",
		"BookingTags": [{
			"Id": 8,
			"Name": "Owner Booking"
		}]
	}, {
		"BookingId": 2299,
		"OrderTime": "2015-10-13T07:28:00.0000000Z",
		"ModifiedTime": "2015-10-28T02:37:37.9070000Z",
		"CheckIn": "2016-02-29",
		"CheckOut": "2016-03-07",
		"Country": "",
		"RenterTotal": 1075.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 153.57,
		"Status": "Active",
		"Source": "Search Engine",
		"BookingTags": []
	}, {
		"BookingId": 2297,
		"OrderTime": "2015-10-13T06:11:00.0000000Z",
		"ModifiedTime": "2015-10-13T06:13:41.2730000Z",
		"CheckIn": "2016-01-02",
		"CheckOut": "2016-01-09",
		"Country": "United Kingdom",
		"RenterTotal": 1345.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 192.14,
		"Status": "Active",
		"Source": "Search Engine",
		"BookingTags": []
	}, {
		"BookingId": 2294,
		"OrderTime": "2015-10-13T03:32:48.5970000Z",
		"ModifiedTime": "2015-10-13T03:32:48.5970000Z",
		"CheckIn": "2016-01-18",
		"CheckOut": "2016-01-25",
		"Country": "GB",
		"RenterTotal": 1295.00,
		"BookingFee": 25.00,
		"PropertyTypes": ["Villa"],
		"RatePerDay": 185.00,
		"Status": "Active",
		"Source": "Search Engine",
		"BookingTags": []
	}]
}

```