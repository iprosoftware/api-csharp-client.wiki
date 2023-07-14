**Request Url: /apis/booking/calc**

_Request Body:_

```
Properties[0].Id=8849&Properties[0].Checkin=2016-01-15&Properties[0].Checkout=2016-01-25&Properties[0].Adults=1&Properties[0].Children=&Properties[0].Infants=&Properties[0].InsuranceBreakages=1&Properties[0].Extras[0].Id=8297&Properties[0].Extras[0].Qty=1&Properties[0].Extras[1].Id=9240&Properties[0].Extras[1].Qty=1&&Properties[0].voucherCode=AB1234
```

* ``InsuranceBreakages``: None = 0, Insurance = 1, BreakagesDeposit =2
* ``voucherCode``: If you supply a voucherCode iPro will validate the code and apply the discount to the booking i.e. &voucherCode=AB1234

Use this API to get a detailed breakdown of the cost of a booking a specific property on the given dates with the specified extras.  The data returned has a breakdown of the costs, including the amount due as a deposit payment and a detailed list of the extras, both the optional extras you've specified when calling the API and any mandatory extras.  It will also tell you if the date range breaks any of the booking rules, along with the warning message to display to the guest if it has.
Use this API to get the data that you display on your booking form after a guest has selected the dates.  You can call the API again during the booking process to get an updated price and breakdown if you give the guest the option to add additional extras whilst booking, and again at the end of the booking process to make sure that you display the correct final total price, deposit price and full price breakdown.

_Response:_

```json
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
		}, {
			"Id": 8299,
			"Name": "Stair Gate Hire",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 15,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10212,
			"Name": "Ski Guide",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 25,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10274,
			"Name": "Linen",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 25,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10628,
			"Name": "Sofa Bed",
			"Title": "Do you require use of the sofa bed? We charge a one of cost of €62 per week",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 62,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10682,
			"Name": "One-off clean",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 50,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10686,
			"Name": "Fishguard to Rosslare",
			"Title": "Fishguard to Rosslare (Low Season 1st Jan - 31st March)",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 150,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10687,
			"Name": "Liverpool to Belfast",
			"Title": "Liverpool to Belfast (low season 1st Jan - 31st March)",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 100,
			"NetPrice": 0,
			"Amount": "",
			"Total": 0,
			"CompulsoryCharge": false,
			"PayableOnOrder": false,
			"InListPrice": false,
			"Visible": false,
			"Taxable": false
		}, {
			"Id": 10696,
			"Name": "Golf",
			"Title": "",
			"GroupName": "Other Extras",
			"Qty": 0,
			"Price": 100,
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