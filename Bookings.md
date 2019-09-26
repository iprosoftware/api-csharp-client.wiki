**Request Url: /apis/bookings?size=15&index=1&term=&bookingstatus=3&propertyids=&repid=&balancestatus=&taskstatus=-1&orderDateFrom=&orderDateTo=&checkinfrom=&checkinto=&IncludeBookingTags=&LocationId=&ExcludeBookingTags=&Sort=CreateDate&SortDirection=desc&modifiedTimeFrom=2015-12-05&modifiedTimeTo=2016-12-05**

* `Sort` can be CreateDate,CheckIn.
* `SortDirection` can be asc,desc.

* `BookingStatus` 
+ 1 Blockout
+ 2 Provisional
+ 3 Booking
+ 4 Cancelled

* ``contactIDs`` Search by single contact or multiple contacts
* `orderDateFrom` & `orderDateTo` Search based on order date of the booking
* `checkinfrom` & `checkinto` Search based on check in date
* `LocationId` Filter bookings by location
* `IncludeBookingTags` Include bookings that have been tagged with x
* `ExcludeBookingTags` Exclube bookings that have been tagged with x
* `modifiedTimeFrom` & `modifiedTimeTo` Monitor booking changes to update in real time
* `bookingID` : You can search by &bookingID=1234 to bring back an exact bookingID

_Response:_

```json

{
	"TotalHits": 23,
	"Items": [ {
	"BookingId": 3352,
        "ExternalReservationID":"12345",
	"OrderTime": "2015-12-29T08:08:00.0000000Z",
	"ModifiedTime": "2016-01-15T01:52:39.2530000Z",
	"CheckIn": "2016-01-01",
	"CheckOut": "2016-01-09",
	"Country": "GB",           
        "RenterAmount":1000.00,
        "BookingFee":25.00,
        "BookingFeeVAT":4.17,
        "HolidayExtras":0.00,
        "InsuranceTotal":0.00,
        "AgentCommission":0.0000,
        "Discount":100.0000,
        "PaymentCharges":0.00,
        "Compensation":0.00,
        "RenterBalance":0.00,
        "Commission":0,
        "CommissionVAT":20.0000,
        "SecurityDeposit":100.00,
	"RenterTotal": 500.00,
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
                        "Price":95.00,
                        "ExtraNetPrice":50.00,
                        "PayableToOwner":true
                     },
                     {
                        "Name":"Extra 2",
                        "Qty":2,
                        "Price":30.00,
                        "ExtraNetPrice":50.00,
                        "PayableToOwner":true
                     }
               ],
         "TransactionID": "40e47410-2733-4194-b194-c7b1c44c09ff",
         "Currency": "£",
         "Deposit": 450,
         "DepositDueDate": "19/07/2018",
         "Balance": 450,
         "BalanceDueDate": "19/07/2018",
         "GuestNotes":"guest notes test",
         "HouseKeeperNotes":"house keper notes test",
         "InternalNotes": "internal notes test"
	}]
}

```

If you wish to use the secure payment pages built into iPro you can use the TransactionID to build a URL i.e. 
https://booking.clientdomain.com/ipro/webmethod.ashx?methodName=ipro.payments.payonline&transactionId=40e47410-2733-4194-b194-c7b1c44c09ff