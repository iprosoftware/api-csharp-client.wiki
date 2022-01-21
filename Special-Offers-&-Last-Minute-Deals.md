**Request Url: /apis/specialoffers?propertyID=8707,8708,8709&type=specificDates**

Within our UI, users can set a variety of discounts:

**1/ Specific Dates **

This is used when adding a discount for an individual week or a date range:
i.e.

**Individual Week**
![](https://www.iprodemo.co.uk/media/3595551/Specific-Special-Offer.png)
Bookings for this specific week will receive a 10% discount

**Date Range**
![](https://www.iprodemo.co.uk/media/3595898/Specific-Dates-Range-Special-Offer.png)

Any 7 night booking between these dates will receive a 10% discount

2/ Last Minute 
![](https://www.iprodemo.co.uk/media/3595914/Last-Minute-Discount.png)

This example shows a rolling last minute discount of 10% for any 7 nights or longer booking which starts within 30 days

3/ Early Bird
![](https://www.iprodemo.co.uk/media/3595906/Early-Bird-Discount.png)

This example shows a rolling early bird discount of 10% for any 7 nights or longer bookings that start outside of 365 days or more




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
        "Discount": 0.20,
        "DiscountFormat": 1,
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
* ``Type `` : StayLength, EarlyBird, LastMinute
* ``Discount `` : The amount of the discount - This could be a % or a fixed amount
* ``DiscountFormat`` : 0 = Percentage, 1 = Fixed Amount
* ``StartDate `` : When is the offer applicable from
* ``EndDate `` : When is the offer applicable to
* ``Nights `` : Minimum number of nights required to activate the special offer
* ``CalculateOnFinalPrice `` : If true, it means the discount is calculated after any other discount is added
* ``Seasons `` : Is the offer limited to a rental season i.e Peak, Summer
* ``Condition `` : Number of nights before check in to activate the special offer
* ``Weeks `` : This will list the specific weeks that can be booked with the offer
* ``StartDate `` : Check in date of the offer
> * ``Enddate `` : Check in date of the offer
> * ``Was `` : This shows the original price
> * ``Now `` : This shows the price after the offer has been applied
> * ``Saving `` : This shows the saving
> * ``URL `` : URL of the offer to book via the iPro web page
> * ``Available `` : This should always say true, as if not available the week will not be listed.
* ``DiscountTypeID `` : Type of offer
> * ``DiscountTypeID = 1 `` : Length of Stay offer
> * ``DiscountTypeID = 2 `` : Early Bird offer - i.e. book early to get the best deal
> * ``DiscountTypeID = 3 `` : Last Minute offer