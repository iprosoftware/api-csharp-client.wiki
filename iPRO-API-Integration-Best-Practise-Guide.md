# **iPRO API Integration Guide**


## **Overview**
This guide walks you through a sequence of API endpoints that enable a smooth integration of iPRO's booking and property management functionalities into your web platform. By setting up these endpoints, you can retrieve property data, check availability, calculate booking costs, and handle lead creation and booking processes. It also covers managing property updates and availability checks through automated CRON jobs.


## **1. Get Property List**
**Request URL:** `/apis/properties`

This endpoint retrieves the list of all properties available in the iPRO system. The response will contain a list of property IDs and their associated details, which you can use for further API calls.

**Response Example**

```
[
  {
    "PropertyId": 6921,
    "PropertyReference": 1
  },
  {
    "PropertyId": 6931,
    "PropertyReference": 2
  }
]
```

## **2. Pull Property Information**
**Request URL:** `/apis/properties/{propertyId}`

Use this endpoint to pull detailed information for a specific property. You’ll need to pass the property ID in the URL.

* **Request Parameter:** `{propertyId}` (Compulsory)
  *  The unique property ID.

**Response Example**

```
{
   "Id": 8864,
   "Name": "Villa Mountain View",
   "Suspended": false,
   "Withdrawn": false,
   "HideOnWebsite": false,
   "HideCalendar": false,
   "DisableOnlineBooking": false,
   "MinRate": 1395,
   "MaxRate": 1795,
   "Currency": "£",
   "CurrencyISO": "GBP",
   "Intro": "This fabulous, contemporary villa...",
   "Address": "145 Calle Alamo Park, Golf del Sur, Tenerife",
   "Postcode": "38639",
   "Country": "Canary Islands",
   "Attributes": {
      "Property Type": [{ "Id": 1368, "Name": "Villa" }],
      "Bedrooms": [{ "Id": 1325, "Name": "4" }],
      "Bathrooms": [{ "Id": 1381, "Name": "5" }],
      "Sleeps": [{ "Id": 1195, "Name": "8" }],
      "Amenities": [
         { "Id": 1254, "Name": "Air Conditioning" },
         { "Id": 1265, "Name": "Wi-Fi" },
         { "Id": 1249, "Name": "BBQ" }
      ]
   },
   "Images": [
      { "Id": 11543, "Source": "http://azores-dev5.iprostage.com/media/1578868/AH759-Terrace.jpg" }
   ]
}
```

## **3. Day Availability API (Live Availability)**
**Request URL:** `/apis/property/dayavailability?propertyId={propertyId}&start={startDate}&end={endDate}`

This endpoint checks the availability of a property for specific days.

* **Request Parameter:**
  * `propertyId:` ID of the property to check.
  * `startDate:` Starting date for availability (in `YYYY-MM-DD` format).
  * `endDate:` Ending date for availability.

The response will provide live availability data for the property between the start and end dates specified.

**Response Example**

```
         "14":"OB",
         "15":"OB",
         "16":"OB",
         "17":"OB",
         "18":"OB",
         "19":"OB",
         "20":"OB",
         "21":"OB",
         "22":"OB",
         "23":"OB",
         "24":"OB",
         "25":"OB",
         "26":"OB",
         "27":"OB",
         "28":"OB",
         "29":"OB",
         "30":"OB",
         "31":"OB"
      },
      "9":{
         "1":"OB",
         "2":"OB",
         "3":"OB",
         "4":"OB",
         "5":"OB",
         "6":"OB",
         "7":"OB",
         "8":"OB",
         "9":"OB"
      }
   }
}
```

## **4. Calculate Booking (Get Prices)**

**Request URL:** `/apis/property/calculatebooking?propertyId={propertyId}&start={startDate}&end={endDate}&adults={adults}&children={children}&infants={infants}`

This endpoint calculates the booking price based on the selected dates and number of guests.

* **Request Parameter:**
  * `propertyId`: ID of the property.
  * `startDate`: Check-in date.
  * `endDate`: Check-out date.
  * `adults`: Number of adults.
  * `children`: Number of children (Optional).
  * `infants`: Number of infants (Optional).

This will return the total price and any other financial details required to finalise the booking.

[View API guide](https://github.com/iprosoftware/api-csharp-client/wiki/Calculate-Booking)

**Response Example**

```
{
	"BalanceDueDate": "2015-12-18",
	"BookingFee": 25,
	"FullPaymentValue": 175,
	"DepositPaymentValue": 45,
	"Currency": "€",
	"VATRate": 20,
	"PropertyItems": [{
		"Id": 8849,
		"Title": null,
		"Discount": 0,
		"Extras": 135,
		"Insurance": 5,
		"AgentFee": 0,
		"AccommodationCost": 175,
		"SmallPartyDiscount": 0,
		"BreakagesDeposit": 0,
		"BreakagesDepositInTotalPrice": false,
		"Availability": false,
		"MinStayPassed": true,
		"ChangeoverPassed": true,
		"voucherCode": 1,
		"Message": "Booking overlaps with another booking.",
		"ExtraItems": [{
			"Id": 8297,
			"Name": "Cot Hire",
			"Title": "Travel Cot (including bedding)",
			"GroupName": "Other Extras",
			"Qty": 1,
			"Price": 15,
			"NetPrice": 0,
			"Amount": "€25",
			"Total": 25,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 9240,
			"Name": "Air Conditioning",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 1,
			"Price": 75.00,
			"NetPrice": 0,
			"Amount": "€110",
			"Total": 110,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 9241,
			"Name": "Pool Heating (Summer)",
			"Title": "Pool heating required during the Summer Months from May to Sept",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 75.00,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 8298,
			"Name": "Highchair Hire",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 10,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}]
	}]
}
```

## **5. Create Lead**

**Request URL:** `/apis/leads/create`

This endpoint allows you to create a lead. The lead information can later be used to create a booking.

* **Request Parameters:**
  * Include contact details such as `FirstName`, `LastName`, `Email`, `Telephone`, `Mobile`, and `City`.

This will return a lead ID, which is essential when creating a booking.

[View API guide](https://github.com/iprosoftware/api-csharp-client/wiki/Create-Enquiry)

**Response Example**

```
{
  "Id": 4373,
  "Adults": 2,
  "Children": 1,
  "Infants", "1",
  "Pets": "1",
  "Budget": null,
  "Comments": "Test from iPro",
  "Notes": "Added from website IP 123.6.6.6.1 07/07/2020 14:53",
  "Days": null,
  "Email": "dayi@ipro-software.com",
  "StartDate": "2015-11-23",
  "EndDate": "2015-11-30",
  "FullName": "Dayi Chen",
  "Mobile": "13599927367",
  "Phone": null,
  "Properties": [
    "8849",
    "8862"
  ],
  "CreateDate": "2015-10-23T09:49:17.0365971Z",
  "Currency": "€",
  "NatureOfStay": "Birthday"
}
```

## **6. Create Booking**
**Request URL:** `/apis/booking`

This endpoint pushes a new booking to iPRO. You can create various booking types such as provisional bookings, owner bookings, or standard bookings with or without payments.

* **Key Query Parameters:**
  * `PaidAmount`: Specify the payment amount or set `PaidAmount=0` for provisional bookings.
  * `Contact`: Include contact details such as `FirstName`, `LastName`, `Email`, and `Mobile`.
  * `Properties[0].Id`: Property ID.
  * `Properties[0].Checkin`: Check-in date.
  * `Properties[0].Checkout`: Check-out date.
  * `Properties[0].LeadGuestName`: Lead guest’s name.
  * `Properties[0].Adults`: Number of adults.
  * `PaymentMethod`: Payment method used (e.g., `Debit Card`).

This call will return a `BookingId` and a `PaymentUrl` if payments are involved.

[View API guide](https://github.com/iprosoftware/api-csharp-client/wiki/Create-Booking)

**Response Example**

```
{
  "Success": true,
  "BookingId": 3347,
  "PaymentUrl":"http://booking.clientdomain.com/tenerife/golf-del-sur/villa-mountain-view?alttemplate=make-booking-payment&id=3683"
}
```

## **7. Check Properties Last Updated**

To ensure your property details are up-to-date, you need to monitor for updates in property information or rates. This is done by setting up a **CRON job** that checks for updates.

**Request URL:** `/apis/properties/lastupdated?lastUpdated={time}`

* **Request Parameter:**
  * `lastUpdated`: Time in minutes to check for property updates.

This will return a list of properties with updated details or rates within the specified timeframe.

**Response Example**

```
[
    {"PropertyId":7858,"Details":{"Rates":"No","PropertyDetails":"Yes"}},
    {"PropertyId":7864,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}},
    {"PropertyId":7902,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}}
]
```

If the `Rates` or `PropertyDetails` are marked as updated, you will need to call the respective detail or rate endpoints to get the latest information.

## **8. Properties Availability Check**

In addition to checking property updates, it’s important to monitor property availability, especially when new bookings or blockouts occur. Use this endpoint to track properties with updated availability:

**Request URL:** `/apis/property/dayavailabilitycheck?lastUpdated={time}`

* **Request Parameter:**
  * `lastUpdated`: Time in minutes to check for changes in availability.

**Response Example:**

```
[
    {"PropertyIDs":[7858,7864,7902]}
]
```

This will return a list of property IDs that have had availability changes, such as bookings or blockouts.

## **9. CRON Job Setup for Property Updates and Availability**

To keep your website or application synchronized with iPRO, set up a CRON job that runs every minute to check for property updates and availability changes.

1. **Check for property details or rates updates:**
   Call `/apis/properties/lastupdated?lastUpdated=1` every minute.

2. **Check for availability changes:**
   Call `/apis/property/dayavailabilitycheck?lastUpdated=1` every minute.

3. **Log the Success of Each CRON Job:**
   Track the time of the last successful CRON job. If your job fails and misses updates, adjust the `lastUpdated` parameter accordingly 
   (e.g., if the last successful check was 30 minutes ago, use `lastUpdated=30`).

## **Conclusion**

By following these steps, you can integrate iPRO's APIs into your platform, allowing you to manage property data, check availability in real-time, calculate booking costs, and process bookings efficiently. Setting up a reliable CRON job will ensure that your property information remains accurate and up-to-date with any changes in the iPRO system.

