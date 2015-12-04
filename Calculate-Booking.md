**Request Url: /apis/booking/calc**

_Request:_

```
Properties[0].Id=8849&Properties[0].Checkin=2016-01-15&Properties[0].Checkout=2016-01-25&Properties[0].Adults=1&Properties[0].Children=&Properties[0].Infants=&Properties[0].Extras[0].Id=8297&Properties[0].Extras[0].Qty=1&Properties[0].Extras[1].Id=9240&Properties[0].Extras[1].Qty=1
```

_Response:_

```json
{
    "BalanceDueDate": "2015-12-28",
    "BookingFee": 25,
    "FullPaymentValue": 2820,
    "DepositPaymentValue": 584,
    "Currency": "£",
    "VATRate": 20,
    "PropertyItems": [
        {
            "Id": 8849,
            "Title": null,
            "Discount": 0,
            "Extras": 90,
            "Insurance": 5,
            "AgentFee": 0,
            "BreakagesDeposit": 0,
            "BreakagesDepositInTotalPrice": true,
            "Availability": true,
            "MinStayPassed": true,
            "ChangeoverPassed": true,
            "Message": null,
            "ExtraItems": [
                {
                    "Id": 8297,
                    "Name": "Cot Hire",
                    "Title": "Travel Cot (including bedding)",
                    "GroupName": "Other Extras",
                    "Qty": 1,
                    "Price": 15,
                    "NetPrice": 0,
                    "Amount": "£15",
                    "Total": 15
                },
                {
                    "Id": 9240,
                    "Name": "Air Conditioning",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 1,
                    "Price": 75,
                    "NetPrice": 0,
                    "Amount": "£75",
                    "Total": 75
                },
                {
                    "Id": 9241,
                    "Name": "Pool Heating (Summer)",
                    "Title": "Pool heating required during the Summer Months from May to Sept",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 75,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 8298,
                    "Name": "Highchair Hire",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 10,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 8299,
                    "Name": "Stair Gate Hire",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 15,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10212,
                    "Name": "Ski Guide",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 25,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10274,
                    "Name": "Linen",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 25,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10628,
                    "Name": "Sofa Bed",
                    "Title": "Do you require use of the sofa bed? We charge a one of cost of €62 per week",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 62,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10682,
                    "Name": "One-off clean",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 50,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10686,
                    "Name": "Fishguard to Rosslare",
                    "Title": "Fishguard to Rosslare (Low Season 1st Jan - 31st March)",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 150,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10687,
                    "Name": "Liverpool to Belfast",
                    "Title": "Liverpool to Belfast (low season 1st Jan - 31st March)",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 100,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                },
                {
                    "Id": 10696,
                    "Name": "Golf",
                    "Title": "",
                    "GroupName": "Other Extras",
                    "Qty": 0,
                    "Price": 100,
                    "NetPrice": 0,
                    "Amount": "",
                    "Total": 0
                }
            ]
        }
    ]
}
```