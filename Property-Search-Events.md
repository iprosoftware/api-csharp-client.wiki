**Request Url: /apis/searcheventlistings?size=15&index=1&checkIn=2021-09-21&checkout=2021-10-21&LocationID=&Adults=1&Children=&Nights=&flexiblenights&PriceFilterType=Nightly&NightlyPriceRange=10,600&WeeklyPriceRange=&Attributes=123,456&Sort=Bedrooms&SortDirection=asc&IsBrokenRule=false

This API is simillar to [Property Search](https://github.com/iprosoftware/api-csharp-client/wiki/Property-Search) but included some additional fields relating to events.

* `checkin` Set the start date of the booking, this can be the earliest date they can travel

* `checkout` Set the end date of the booking, this can be the latest date they can travel to

* `nights` If you use the night filter, you can display properties that have x nights available between two dates i.e. 7 nights between the 1st and 31st August

* `flexiblenights` You can set here the variance between the start date you entered and the checkout date you entered. i.e 7 nights between the 1st and 8th August with 3 night flexibility will search from 29th July for 7 nights up to 4th August for 7 nights.

* `Location` As with Attributes, you will need to call `apis/locations` to get all location IDs. You can then submit the ID to filter to the location.

* `PriceFilterType` can be "Nightly" or "Weekly".

If it is Nightly, then `NightlyPriceRange` should be set. You would enter 0,150 this will provide a nightly range of 0 - 150 per night

If it is Weekly, then `WeeklyPriceRange` should be set.  You would enter 0,550 this will provide a nightly range of 0 - 550 per week

* `Attributes` First call this api: `apis/amenities` to get all the attributes and cache them in your system.

For example, you see the json data in that page: https://github.com/ipro-software/api-csharp-client/wiki/Attributes, if you want to get the result with attributes: 4 double beds, 4th Floor, then you can pass the attributes parameter in the api. 

The request url will be like /apis/propertysearch?size=15&index=1&checkIn=2015-09-21&checkout=2015-10-21&Adults=1&Children=&**attributes=7052,1350**

* `Sort` Possible values: Sleeps, Bedrooms, Bathrooms, Price

* `SortDirection` Possible values: asc, desc. The default value is desc.

* `IsBrokenRule` Possible values: false, true, any.  

False: return only those properties where the booking rules haven't been broken

True: Return only the properties where the booking rules have been broken

any: return all matching properties regardless of if the booking rules have been broken.  The default value is false

The values returned in the Attributes for Indoor Space and Outdoor Space come from the Build Size and Plot Size fields.

_Response:_

```json
{
    "TotalHits": 1,
    "Items": [
        {
            "Id": 81376,
            "Name": "Wedding Venue",
            "Title": "Magnificent 18th-century bastide with 7 bedrooms and large pool set within 15 hectares of private grounds",
            "Reference": "20032",
            "Description": "This imposing 18th-century bastide set in extensive grounds was the first provencal home of Albert Camus !",
            "Location": "L'Isle-sur-la-Sorgue",
            "Image": "www.example.com/media/7486460/manoirsorgue02.jpg?id=81038&scale=both&mode=crop&quality=70&width=350&height=250",
            "Price": 17650.00,
            "PricingFrom": 0.0,
            "PriceRange": "€9,950 - €20,350",
            "IsAvailable": true,
            "IsBrokenRule": false,
            "AverageRating": 10.0,
            "BrandId": 1,
            "BrandName": "iPro Holidays",
            "Attributes": {
                "Theme": [
                    "Rural"
                ],
                "Rental Type": [
                    "Holiday Rentals",
                    "French Connections"
                ],
                "Property Type": [
                    "Chateau"
                ],
                "Swimming Pool": [
                    "Rectangular",
                    "Heated Pool"
                ],
                "Pool Sizes": [
                    "18m x 8m"
                ],
                "Bedrooms": [
                    "7"
                ],
                "Bathrooms": [
                    "6"
                ],
                "Sleeps": [
                    "14"
                ],
                "Services Included": [
                    "Staff"
                ],
                "Facilities": [
                    "Internet",
                    "Central Heating",
                    "Fireplace",
                    "Microwave",
                    "International TV Channels",
                    "Washing Machine",
                    "Clothes Dryer",
                    "Gas BBQ",
                    "AC"
                ],
                "Parking": [
                    "Secure",
                    "4+"
                ],
                "Suitability": [
                    "Villas for Kids",
                    "Corporate Events",
                    "Photo Shoots",
                    "Weddings",
                    "Villas for Large Groups",
                    "Birthdays and Anniversaries"
                ],
                "Activities": [
                    "Cycling",
                    "Hiking"
                ],
                "Kitchen Facilities": [
                    "Cooker & Hob",
                    "Microwave",
                    "Dishwasher",
                    "Fridge / Freezer",
                    "Iron & Ironing Board",
                    "Cooking Utensils & Cutlery",
                    "Ice Maker"
                ],
                "Property Status: Sale or Rental": [
                    "Rental"
                ],
                "Included within your stay": [
                    "Linen & Towels",
                    "End of stay cleaning"
                ],
                "Standing Cocktail": [
                    "150"
                ],
                "Banquet Seating": [
                    "100"
                ],
                "Boardroom Seating": [
                    "50"
                ],
                "Outside": [
                    "Pool",
                    "Terrace",
                    "Lawn"
                ],
                "Indoor space": [
                    "500"
                ],
                "Outdoor space": [
                    "150000"
                ]
            }
        }
    ]
}
```