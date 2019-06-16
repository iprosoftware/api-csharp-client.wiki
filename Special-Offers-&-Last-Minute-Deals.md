**Request Url: /apis/specialoffers?propertyID=8707,8708,8709&type=specificDates**

### propertyID
List of unique references numbers of the properties (umbraco Node ID)<br />
If you leave the propertyID blank it will call all properties

### Type
Can be: SpecificDates, LastMinute, EarlyBird

We have 3 types of offers:
**SpecificDate**: This is a specific date i.e. 1st Jan - 8th Jan <br />
**SpecificDate**: You can also display a range i.e 1st - 30th January (7 Nights)<br />
**LastMinute**: Booking within x nights before check in<br />
**EarlyBird**: Booking Prior to x nights before check in<br /><br />

The API would then list all of the available weeks with price for that property based on the offer rule.<br />

`[{<br />
"PropertyId":10328,<br />
"Type":"StayLength",<br />
"DiscountPercentage":0.00,<br />
"StartDate":"28/09/2018",<br />
"EndDate":"23/11/2018",<br />
"Nights":null,<br />
"CalculateOnFinalPrice":false,<br />
"Seasons":"All",<br />
"Condition":8,<br />
"Weeks":[]},<br />
{<br />
"PropertyId":10328,<br />
"Type":"StayLength",<br />
"DiscountPercentage":0.10,<br />
"StartDate":"28/09/2018",<br />
"EndDate":"23/11/2018",<br />
"Nights":null,<br />
"CalculateOnFinalPrice":false,<br />
"Seasons":"All",<br />
"Condition":2,"Weeks":<br />
[<br />
{"StartDate":"05/11/2018",<br />
"EndDate":"12/11/2018",<br />
"Was":390,<br />
"Now":351,<br />
"Saving":39,<br />
"URL":"/llyn-peninsula/pwllheli/llys-bach-y-ffor/?checkin=05%2f11%2f2018\u0026checkout=12%2f11%2f2018",<br />
"Available":true},<br />
{"StartDate":"12/11/2018",<br />
"EndDate":"19/11/2018",<br />
"Was":390,"Now":351,<br />
"Saving":39,<br />
"URL":"/llyn-peninsula/pwllheli/llys-bach-y-ffor/?checkin=12%2f11%2f2018\u0026checkout=19%2f11%2f2018",<br />
"Available":true}<br />
]<br />
}<br />
]`

The StartDate and EndDate would be based on the booking rules, i.e. AllowedStartDays, availability

If property is a saturday changeover, then the weeks would be listed as followings:

7th - 14th August <br />
14th - 21st August<br />
21st - 28th August<br /><br />

As the offers are only applicable if the week is between the start and end date of the offer.

LastMinute<br />
No, of nights before check in Seasons Applicable - All, Peak, Off Peak, Summer - If blank the API should mark as 'All' <br />
Calculate on Final Price = False / True, if true they calculate the discount after all discounts<br />
Today's Date = 19th July 2015<br />
[{
    "PropertyId": 7572,
    "Type": LastMinute,
    "DiscountPercentage": 0.30
    "StartDate": 19/07/2016,
     "EndDate": 09/08/2016,
     "Nights": 21,
     "CalculateOnFinalPrice", False,
     "Seasons": All,
}]

The API would then list all of the available weeks with price for that property based on the offer rule.

    "StartDate": 19/07/2016,
     "EndDate": 26/07/2016,
     "Was": 1000,
     "Now": 800,
     "Saving": 200,
     "URL": /location/pembrokeshire/north-pembrokeshire/st-davids-peninsula/st-davids/carn-llidi-cottage/?&checkin=19%2F07%2F2016&checkout=26%2F07%2F2016
     "Available: True,

    "StartDate": 26/07/2016,
     "EndDate": 02/08/2016,
     "Was": 1000,
     "Now": 800,
     "Saving": 200,
     "URL": /location/pembrokeshire/north-pembrokeshire/st-davids-peninsula/st-davids/carn-llidi-cottage/?&checkin=26%2F07%2F2016&checkout=02%2F08%2F2016
     "Available: True,