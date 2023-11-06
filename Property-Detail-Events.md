**Request Url: /apis/propertyevents/{propertyId}**

* `propertyId` is the property id, it is integer.

This API is simillar to [Property Detail](https://github.com/iprosoftware/api-csharp-client/wiki/Property-Detail) but included some additional fields relating to events.  These are stored in the following optional fields on the "Weddings & Events" tab in the propertyCMS.
* WeddingDescription
* PricingAndAvailability
* PricingFrom

_Response:_

```json
{
    "Id": 81376,
    "OwnerCompanyId": 30309,
    "OwnerContactId": 30256,
    "BrandId": 1,
    "BrandName": "iPro Holidays",
    "Name": "Wedding Venue",
    "PropertyName": "Wedding Venue",
    "Title": "Magnificent 18th-century bastide with 7 bedrooms and large pool set within 15 hectares of private grounds",
    "Suspended": false,
    "Withdrawn": false,
    "HideOnWebsite": false,
    "DisableOnlineBooking": false,
    "PropertyReference": "20032",
    "ContractRenewalDate": null,
    "PropertyWebsite": "https://example.com/",
    "Currency": "€",
    "CurrencyISO": "EUR",
    "HideRates": false,
    "MinRate": 5000.0,
    "MaxRate": 20000.0,
    "RatesIncludeVat": false,
    "Commission": 20.00,
    "BreakagesDeposit": 9000.0,
    "AvailabilityNotes": "",
    "Intro": "This imposing 18th-century bastide set in extensive grounds was the first provencal home of Albert Camus!",
    "MainDescription": "\r\n<p>Built in 1736 and very recently renovated throughout to a high\r\nstandard, this bastide is set in large grounds of 15 hectares,\r\nwhich includes a large swimming pool of 18 x 8m with a pool\r\nhouse.</p>\r\n\r\n<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed nisl dolor, malesuada sit amet posuere vitae, lobortis eu lectus. Fusce nec rutrum nulla. Sed eleifend turpis in facilisis cursus. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nunc at nunc venenatis, accumsan magna non, accumsan massa. Integer at vestibulum quam. Vivamus id enim quis libero suscipit consectetur at nec dolor. Ut dignissim, elit in gravida ultricies, nunc velit sodales lectus, ac congue quam lacus et tellus.</p>\r\n",
    "RegionDescription": "",
    "LocationDescription": "",
    "Warnings": "",
    "RentalNotesTitle": null,
    "RentalNotes": "<p>Housekeeping is included in the price on a 2 times a week basis, each slot for 3 hours for a total of 6 hours of cleaning per week.</p>",
    "RentalNotesTitle1": "",
    "RentalNotes1": "",
    "VirtualTour": "",
    "VirtualTourTitle": "",
    "Address": "1 Ady Street ",
    "Address2": null,
    "City": "A City",
    "County": null,
    "Postcode": null,
    "Country": "France",
    "OwnerPropertyName": "A N Other",
    "Url": "http://example.org/",
    "GeoLocation": "43.000000000000000,5.000000000000000,15",
    "Pros": "Incredible 18th-century property full of history",
    "Cons": "",
    "BuildSize": "500",
    "PlotSize": "150000",
    "Licence": "",
    "Location": [
        "South of France Villas",
        "Provence"
    ],
    "TrustPilotTag": "",
    "SEOTitle": "",
    "SEOKeywords": "",
    "SEODescription": "",
    "Attributes": {
        "Theme": [
            "Rural"
        ],
        "Rental Type": [
            "Holiday Rentals"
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
            "Air con",
            "Internet",
            "Central Heating",
            "Fireplace",
            "Microwave",
            "International TV Channels",
            "Washing Machine",
            "Clothes Dryer",
            "Gas BBQ"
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
        ]
    },
    "Rooms": [
        {
            "Sleeps": 2,
            "RoomNumbers": [],
            "Id": 81379,
            "NodeName": "Bedroom 1",
            "Name": "Bedroom 1",
            "Description": "Double or twin bedded room suite with 180cm bed, fridge, ensuite bathroom with shower, 2 basins and separate WC.",
            "Amenities": [
                "KING SIZE BED"
            ],
            "Type": 0,
            "Floor": 1722
        },
        {
            "Sleeps": 2,
            "RoomNumbers": [],
            "Id": 81380,
            "NodeName": "Bedroom 2",
            "Name": "Bedroom 2",
            "Description": "Double or twin bedded room suite with 180cm bed, ensuite bathroom with bath, basin and WC.",
            "Amenities": [
                "KING SIZE BED"
            ],
            "Type": 0,
            "Floor": 1721
        },
        {
            "Sleeps": 2,
            "RoomNumbers": [],
            "Id": 81381,
            "NodeName": "Bedroom 3",
            "Name": "Bedroom 3",
            "Description": "Double or twin-bedded room with ensuite bathroom with shower, basin and WC.",
            "Amenities": [
                "KING SIZE BED"
            ],
            "Type": 0,
            "Floor": 1721
        },
        {
            "Sleeps": 2,
            "RoomNumbers": [],
            "Id": 81382,
            "NodeName": "Bedroom 4",
            "Name": "Bedroom 4",
            "Description": "Double bedroom suite with 180cm bed, en-suite bathroom with bath, shower, two basins and WC.",
            "Amenities": [
                "KING SIZE BED"
            ],
            "Type": 0,
            "Floor": 1722
        },
        {
            "RoomType": "KITCHEN",
            "Id": 81389,
            "NodeName": "Kitchen",
            "Name": "Kitchen",
            "Description": "",
            "Amenities": [],
            "Type": 1,
            "Floor": 1720
        },
        {
            "RoomType": "LIVING ROOM",
            "Id": 81390,
            "NodeName": "Living Room",
            "Name": "Living Room",
            "Description": "",
            "Amenities": [],
            "Type": 1,
            "Floor": 1720
        },
        {
            "RoomType": "",
            "Id": 81391,
            "NodeName": "Dining Room",
            "Name": "Dining Room",
            "Description": "",
            "Amenities": [],
            "Type": 1,
            "Floor": 1720
        },
        {
            "RoomType": "",
            "Id": 81393,
            "NodeName": "Games Room",
            "Name": "Games Room",
            "Description": "",
            "Amenities": [],
            "Type": 1,
            "Floor": 1720
        },
        {
            "RoomType": "BATHROOM",
            "Id": 81394,
            "NodeName": "Bathroom 1",
            "Name": "Bathroom 1",
            "Description": "Ensuite bathroom with shower, 2 basins and separate WC.",
            "Amenities": [],
            "Type": 1,
            "Floor": 1722
        },
        {
            "RoomType": "BATHROOM",
            "Id": 81395,
            "NodeName": "Bathroom 2",
            "Name": "Bathroom 2",
            "Description": "Ensuite bathroom with bath, basin and WC.",
            "Amenities": [],
            "Type": 1,
            "Floor": 1721
        },
        {
            "RoomType": "BATHROOM",
            "Id": 81396,
            "NodeName": "Bathroom 3",
            "Name": "Bathroom 3",
            "Description": "Ensuite bathroom with shower, basin and WC.",
            "Amenities": [],
            "Type": 1,
            "Floor": 1721
        }
    ],
    "Distances": [
        {
            "Name": "Marseille Provence Airport",
            "Distance": "80",
            "DistanceUnit": "KILOMETRES",
            "DistanceType": "AIRPORT"
        }
    ],
    "Images": [
        {
            "Id": "81038",
            "Name": "Manoirsorgue02",
            "Source": "http://example.com/media/7486460/manoirsorgue02.jpg"
        }
    ],
    "Reviews": {
        "Url": "http://example.com//apis/reviews?propertyId=81376",
        "LastUpdated": "2021-06-30",
        "Count": 3
    },
    "AssignedContacts": [],
    "FloorPlan": "",
    "Press": "",
    "WeddingDescription": "\r\n<div\r\nclass=\"fusion-one-half fusion-layout-column fusion-spacing-yes\">\r\n<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed nisl dolor, malesuada sit amet posuere vitae, lobortis eu lectus. Fusce nec rutrum nulla. Sed eleifend turpis in facilisis cursus. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nunc at nunc venenatis, accumsan magna non, accumsan massa. Integer at vestibulum quam. Vivamus id enim quis libero suscipit consectetur at nec dolor. Ut dignissim, elit in gravida ultricies, nunc velit sodales lectus, ac congue quam lacus et tellus.</p>\r\n",
    "PricingAndAvailability": "\r\n<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed nisl dolor, malesuada sit amet posuere vitae, lobortis eu lectus. Fusce nec rutrum nulla. Sed eleifend turpis in facilisis cursus. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nunc at nunc venenatis, accumsan magna non, accumsan massa. Integer at vestibulum quam. Vivamus id enim quis libero suscipit consectetur at nec dolor. Ut dignissim, elit in gravida ultricies, nunc velit sodales lectus, ac congue quam lacus et tellus.</p>\r\n",
    "PricingFrom": "€5000 per night (minimum 3 nights)"
}
```
