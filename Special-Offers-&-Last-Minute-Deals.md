**Request Url: /apis/specialoffers?propertyID=8707&type=specificDates**

propertyID: The unique reference number of the property (umbraco Node ID)
Type: SpecificDates, LastMinute, EarlyBird

We have 3 types of offers:

SpecificDate: This is a specific date i.e. 1st Jan - 8th Jan
SpecificDate: You can also display a range i.e 1st - 30th January (7 Nights)
LastMinute: Booking within x nights before check in
EarlyBird: Booking Prior to x nights before check in

The API would then list all of the available weeks with price for that property based on the offer rule.

    "StartDate": 01/08/2016,
     "EndDate": 08/08/2016,
     "Was": 1000,
     "Now": 800,
     "Saving": 200,
     "URL": /location/pembrokeshire/north-pembrokeshire/st-davids-peninsula/st-davids/carn-llidi-cottage/?&checkin=01%2F08%2F2016&checkout=08%2F08%2F2016
     "Available: True,

The StartDate and EndDate would be based on the booking rules, i.e. AllowedStartDays, availability

If property is a saturday changeover, then the weeks would be listed as followings:

7th - 14th August 
14th - 21st August
21st - 28th August

As the offers are only applicable if the week is between the start and end date of the offer.

LastMinute
No, of nights before check in
Seasons Applicable - All, Peak, Off Peak, Summer - If blank the API should mark as 'All'
Calculate on Final Price = False / True, if true they calculate the discount after all discounts
Today's Date = 19th July 2015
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