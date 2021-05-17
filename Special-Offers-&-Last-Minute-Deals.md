**Request Url: /apis/specialoffers?propertyID=8707,8708,8709&type=specificDates**

### propertyID
List of unique references numbers of the properties (umbraco Node ID)<br />
If you leave the propertyID blank it will call all properties

### Type
Can be: SpecificDates, LastMinute, EarlyBird

We have 3 types of offers:<br />
**SpecificDates**: This is a specific date i.e. 1st Jan - 8th Jan. *SpecificDates* You can also display a range i.e 1st - 30th January (7 Nights)<br />
**LastMinute**: Booking within x nights before check in<br />
**EarlyBird**: Booking Prior to x nights before check in<br /><br />

The API would then list all of the available weeks with price for that property based on the offer rule.<br />

**Early Bird**

```
{
        "PropertyId": 22302,
        "Type": "EarlyBird",
        "DiscountPercentage": 0.20,
        "StartDate": "",
        "EndDate": "",
        "Nights": 7,
        "CalculateOnFinalPrice": true,
        "Seasons": "All",
        "Condition": 91,
        "Weeks": [
            {
                "StartDate": "27/08/2021",
                "EndDate": "03/09/2021",
                "Was": 700,
                "Now": 560,
                "Saving": 140,
                "URL": "https://ipro..co.uk/north-coast/deganwy/cottage-1/?checkin=27%2f08%2f2021&checkout=03%2f09%2f2021",
                "Available": true
            }
]
```

* ``PropertyId `` : Unique propertyID for the property with an applicable offer
* ``Type `` : Unique propertyID for the property with an applicable offer
* ``DiscountPercentage `` : Unique propertyID for the property with an applicable offer
* ``StartDate `` : Unique propertyID for the property with an applicable offer
* ``EndDate `` : Unique propertyID for the property with an applicable offer
* ``Nights `` : Unique propertyID for the property with an applicable offer
* ``CalculateOnFinalPrice `` : Unique propertyID for the property with an applicable offer
* ``Seasons `` : Unique propertyID for the property with an applicable offer
* ``Condition `` : Unique propertyID for the property with an applicable offer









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