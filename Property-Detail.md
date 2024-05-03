**Request Url: /apis/property/{propertyId}**

* `propertyId` is the property id, it is integer.
* You can add ?version=2.0 to get a different format for the location and attributes

When using the image URL as returned by the API with no parameters you will get the full size image.  If you are using large images iPRO can resize them by including a few optional parameters on the URL to specify the width and height.  For example, if you wanted an image to be resized to be 600x420 you would add `?width=600&height=420&mode=crop` to the end of the URL, so the full URL would look like `https://www.iprodemo.co.uk/media/1779102/green-grass-near-shoreline-beside-sea-under-blue-sky-132339.jpg?width=600&height=420&mode=crop`

_Response (V1):_

```json
{
  "Id": 8849,
  "OwnerCompanyId": 1705,
  "OwnerContactId": 12,
  "BrandId": 1,
  "BrandName": "iPro Holidays",
  "Name": "Casa Jade",
  "PropertyName": "Casa Jade",
  "Title": "Casa Jade",
  "Suspended": false,
  "Withdrawn": false,
  "HideOnWebsite": false,
  "HideCalendar": false,
  "DisableOnlineBooking": true,
  "PropertyReference": "1",
  "ContractRenewalDate": null,
  "PropertyWebsite": null,
  "Intro": "5 bedroom 3 bathroom luxury Villa, with fully heated swimming pool in Adeje Tenerife. This Villa has everything you would need in a Luxurious Setting. The 2 King-Size Master bedrooms are spacious with there own private balconies and have views of the mountains, pool and surrounding areas.",
  "MainDescription": "\n<p>Casa Jade is a Stunning Modern built Villa, set over 2 storeys\nand&nbsp; is situated within a Quiet Residential area that\noverlooks the fabulous Del Duque Coastline. This Villa still\nretains a more traditional theme, with Quality Furnishings and\nFurniture throughout.&nbsp; There are typical ceramic terraces,\nfront and rear for sun-bathing and the Pool is completely\nsurrounded by synthetic grass for comfort and safety.<br />\n<br />\n This Villa is fully equipped with everything you would need for\nyour stay in a Spacious and Relaxing atmosphere.&nbsp; All bedrooms\nare large, two with en-suite and two with balcony terraces enjoying\nviews of the pool and coast. Great for families and couples who\nneed to be near all the amenities and the beach.<br />\n<br />\n The Heated Swimming Pool (October onwards) is a generous size, 8\nmetres x 5 metres with ample sunbeds and seating for Al Fresco\ndining.<br />\n<br />\n The 'Gran Sur Shopping Complex' is nearby with Bars, Restaurants,\nShops, Supermarket and Taxi Rank and Local Shop is only a 3 minute\nwalk.</p>\n\n<p>&nbsp;</p>\n",
  "Currency": "€",
  "CurrencyISO": "EUR",
  "HideRates": false,
  "MinRate": 1395,
  "MaxRate": 1895,
  "RatesIncludeVat": true,
  "Commission": 200,
  "BreakagesDeposit": 200,
  "RentalNotesTitle": "Booking Notes",
  "RentalNotes": "\n<p><span><em>NB:Prices may be subject to change at the advertiser's\ndiscretion.</em></span></p>\n\n<p><span>The price is for the Villa and not per person.<em><br />\n</em></span></p>\n\n<p>A deposit will be required in advance for every booking. PayPal\navailable for the deposit if required, just ask when booking.\nCredit cards also accepted through PayPal (PayPal charges will\napply).</p>\n\n<p><br />\n <strong>Cancellation policy</strong>: The booking deposit is\nnon-refundable.</p>\n\n<p><br />\n <em>We only accept bookings for two weeks over the Christmas and\nNew Y</em>ear.</p>\n",
  "AvailabilityNotes": "\n<p>availability notes</p>\n",
  "Address": "Calle El Sauce C74 & 15",
  "Address2": "Costa Adeje",
  "City": "Tenerife",
  "County": "Canary Islands",
  "Postcode": "1",
  "Country": "Spain",
  "Url": "http://azores-staging.i-pro3.co.uk/tenerife/costa-adeje/casa-jade/",
  "GeoLocation": "28.0940528753818,-16.7235509083123,19",
  "Pros": "Property Pros",
  "Cons": "Property Cons ",
  "BuildSize": "",
  "PlotSize": "",
  "Licence": "",
  "Warnings": "",
  "Location": [
    "Tenerife",
    "Costa Adeje"
  ],
  "VirtualTour": "",
  "VirtualTourTitle": "",
  "Attributes": {
    "Property Type": [
      "Villa"
    ],
    "Theme": [
      "Golf",
      "Family",
      "Luxury",
      "Beach"
    ],
    "Distances": [
      "Walking Distance to Beach",
      "Walking Distance to Bars/Restaurants",
      "Walking Distance to Taxi Rank"
    ],
    "Amenities": [
      "BBQ",
      "Internet Access",
      "DVD Player",
      "Stereo System",
      "Air Conditioning",
      "Sea Views",
      "Table Tennis",
      "Wi-Fi",
      "Full UK TV- ie BBC & Itv Etc",
      "Flat Screen TV",
      "Garden Furniture",
      "Cot Available",
      "High Chair",
      "Safe",
      "ipod Docking Station"
    ],
    "Kitchen Amenities": [
      "Fridge",
      "Fridge/Freezer",
      "Washing Machine",
      "Microwave",
      "Dishwasher",
      "Cooker & Hob",
      "Coffee Machine",
      "Toaster & Kettle",
      "Iron & Board"
    ],
    "Living Area": [
      "Seating for 8 People"
    ],
    "Bedroom Types": [
      "2 Double beds",
      "4 x Twin Beds"
    ],
    "Bedrooms": [
      "4"
    ],
    "Activities": [
      "Golf",
      "Cycling",
      "Watersports",
      "Places of Interest",
      "Diving Snorkelling",
      "Waterpark",
      "Restaurants",
      "Bars",
      "Nightlife",
      "Supermarkets",
      "Shopping"
    ],
    "Suitability": [
      "Children Welcome",
      "Children Welcome over the age of 10",
      "Elderly Friendly Properties"
    ],
    "Bathrooms": [
      "6"
    ],
    "Sleeps": [
      "4"
    ],
    "Swimming Pool": [
      "Private",
      "Heated"
    ],
    "Local Area": [
      "Local Shop"
    ],
    "Nearest Airport": [
      "Tenerife South"
    ],
    "Security Deposit Required": [
      "£200 GBP"
    ],
    "Rental Agreement Type": [
      "Guaranteed Rental"
    ]
  },
  "SEOTitle": "Casa Jade",
  "SEOKeywords": "Casa Jade",
  "SEODescription": "Casa Jade",
  "Rooms": [
    {
      "Sleeps": null,
      "RoomNumbers": [
        {
          "Number": "dddd",
          "Notes": "ddd"
        }
      ],
      "Id": 10303,
      "NodeName": "Double Bedroom With Sea View",
      "Name": "Double Bedroom With Sea View",
      "Description": "Lovely double bedrooms with everything you need",
      "Amenities": [
        "BED LINEN & TOWELS",
        "ALARM CLOCK",
        "CUPBOARD",
        "DOUBLE BED",
        "BUILT-IN WARDROBES",
        "NIGHT TABLES",
        "READING LAMPS",
        "BALCONY",
        "SATELLITE TV",
        "AIR CONDITIONING"
      ],
      "Type": 0
    },
    {
      "Sleeps": null,
      "RoomNumbers": [
        {
          "Number": "aaaa",
          "Notes": "aaaa"
        }
      ],
      "Id": 10304,
      "NodeName": "Bedroom2",
      "Name": "",
      "Description": "",
      "Amenities": [
        "DOUBLE BED"
      ],
      "Type": 0
    },
    {
      "Sleeps": null,
      "RoomNumbers": [
        {
          "Number": "yyy",
          "Notes": "yyy"
        }
      ],
      "Id": 10305,
      "NodeName": "Bedroom3",
      "Name": "",
      "Description": "",
      "Amenities": [
        "DOUBLE BED"
      ],
      "Type": 0
    },
    {
      "Sleeps": null,
      "RoomNumbers": [],
      "Id": 10306,
      "NodeName": "Bedroom4",
      "Name": "",
      "Description": "",
      "Amenities": [
        "DOUBLE BED"
      ],
      "Type": 0
    },
    {
      "Sleeps": null,
      "RoomNumbers": [],
      "Id": 12821,
      "NodeName": "",
      "Name": "",
      "Description": "",
      "Amenities": [
        "DOUBLE BED"
      ],
      "Type": 0
    },
    {
      "RoomType": "LIVING ROOM",
      "Id": 10488,
      "NodeName": "Explore",
      "Name": "Outside Space",
      "Description": "Lovely garden and pool area",
      "Amenities": [
        "SOFA"
      ],
      "Type": 1
    },
    {
      "RoomType": "LIVING ROOM",
      "Id": 10507,
      "NodeName": "Cinema Room",
      "Name": "Large Cinema Room",
      "Description": "Massive wide screen",
      "Amenities": [
        "SOFA"
      ],
      "Type": 1
    },
    {
      "RoomType": "BATHROOM",
      "Id": 10883,
      "NodeName": "Bathroom",
      "Name": "",
      "Description": "",
      "Amenities": [
        "TOILET"
      ],
      "Type": 1
    },
    {
      "RoomType": "",
      "Id": 12823,
      "NodeName": "Outside Space",
      "Name": "Outside Space",
      "Description": "Lovely garden and pool area",
      "Amenities": [
        "SOFA"
      ],
      "Type": 1
    },
    {
      "RoomType": "",
      "Id": 12824,
      "NodeName": "Large Cinema Room",
      "Name": "Large Cinema Room",
      "Description": "Massive wide screen",
      "Amenities": [
        "SOFA"
      ],
      "Type": 1
    }
  ],
  "Distances": [
    {
      "Name": "Beach xyz",
      "Distance": "10",
      "DistanceUnit": "MINUTES WALK",
      "DistanceType": "BEACH"
    },
    {
      "Name": "Lake",
      "Distance": "1",
      "DistanceUnit": "MINUTES WALK",
      "DistanceType": "BEACH"
    }
  ],
  "TrustPilotTag": "Trust Pilot Tag"
}
```


_Response (V2):_

```json
{
   "Id":8864,
   "OwnerCompanyId":1707,
   "OwnerCompany":null,
   "BrandId":null,
   "ExternalId":null,
   "Name":"Villa Mountain View",
   "PropertyName":"Villa Mountain View",
   "Title":"Villa Mountain View",
   "Suspended":false,
   "Withdrawn":false,
   "HideOnWebsite":false,
   "HideCalendar": false,
   "DisableOnlineBooking":false,
   "PropertyReference":"4",
   "ContractRenewalDate":null,
   "PropertyWebsite":null,
   "Currency":"£",
   "CurrencyISO":"GBP",
   "HideRates":false,
   "MinRate":1395,
   "MaxRate":1795,
   "RatesIncludeVat":false,
   "Commission":10.00,
   "BreakagesDeposit":200,
   "AvailabilityNotes":"",
   "Intro":"This fabulous, contemporary villa, completed in 2009, has been finished to an exceptionally high specification. Situated in an exclusive residential area with 2 golf courses close to hand.\r\n4 spacious en-suite bedrooms, huge conservatory, hot tub and heated swimming pool.",
   "MainDescription":"\r\n\u003cp\u003eThis Fabulous, Contemporary Villa, completed in 2009, has been\r\nfinished to an exceptionally high specification, with \u0027no expense\r\nspared\u0027 on the build quality or furnishings. Thoughtfully designed,\r\nwith magnificent, internal tiling that has to be seen to be\r\nappreciated.\u003cbr /\u003e\r\n Situated in an Exclusive Residential area with 2 Golf Courses\r\nclose to hand.\u003cbr /\u003e\r\n\u003cbr /\u003e\r\n There are 4 very spacious bedrooms, all with en-suite bathrooms\r\nand an additional fully tiled \u0027wet-room\u0027 downstairs next to the\r\nSpa/Jacuzzi Relaxation Room.\u003cbr /\u003e\r\n The Architect designed the Lounge with featured Roman Archways\r\nthat lead into the Dining area and then the Luxury Kitchen with\r\nseparate Utility Room. Very tasteful!\u003cbr /\u003e\r\n\u003cbr /\u003e\r\n The huge Conservatory houses the 6 person Hot Tub Jacuzzi and is\r\nfurnished with additional lounging seats for relaxation.\u003cbr /\u003e\r\n The heated swimming pool is set within it\u0027s own terraced,\r\nentertainments area and is totally private. There is a BBQ, with\r\nkitchen units, Bar, Music System, TV, Dining area for 6-8 persons,\r\ntoilet and shower.\u003cbr /\u003e\r\n The Gardens are relatively maintenance free and extend around the\r\nrear, sides and front of the property.\u003c/p\u003e\r\n",
   "InternalRentalNotes":null,
   "BrochurePage":null,
   "PropertyNameTitle":null,
   "PropertySummary":null,
   "PropertyDescription":null,
   "RegionDescription":null,
   "LocationDescription":null,
   "OwnerListingStory":null,
   "Warnings":"\r\n\u003cp\u003ethis is a warning\u003c/p\u003e\r\n\r\n\u003cp\u003e\u0026nbsp;\u003c/p\u003e\r\n\r\n\u003cp\u003ethis is a warning\u003c/p\u003e\r\n",
   "RentalNotesTitle":"Booking Information",
   "RentalNotes":"\r\n\u003cp\u003e\u003cspan\u003e\u003cem\u003eNB:Prices may be subject to change at the advertiser\u0027s\r\ndiscretion.\u003c/em\u003e\u003c/span\u003e\u003c/p\u003e\r\n\r\n\u003cp\u003e\u003cspan\u003e\u003cem\u003eThe price is for the Villa and not per person.\u003cbr /\u003e\r\n\u003c/em\u003e\u003c/span\u003e\u003c/p\u003e\r\n\r\n\u003cp\u003ePrices are for the property per week in\r\n\u003cstrong\u003eGBP\u003c/strong\u003e.\u003cbr /\u003e\r\n A deposit will be required in advance for every booking.\u003cbr /\u003e\r\n \u003cstrong\u003eCancellation policy\u003c/strong\u003e: The booking deposit is\r\nnon-refundable.\u003c/p\u003e\r\n\r\n\u003cp\u003eWe only accept bookings for 2 weeks over the Christmas and New\r\nYear Period\u003c/p\u003e\r\n",
   "RentalNotesTitle1":null,
   "RentalNotes1":null,
   "VirtualTour":"",
   "VirtualTourTitle":"",
   "Directions":null,
   "Address":"145 Calle Alamo Park",
   "Address2":"Alamos Parque",
   "City":"Golf del Sur",
   "County":"Tenerife",
   "Postcode":"38639",
   "Country":"Canary Islands",
   "OwnerPropertyName":null,
   "Url":"/tenerife/golf-del-sur/villa-mountain-view/",
   "GeoLocation":"28.03161886444738,-16.604538852887003,19",
   "Pros":"",
   "Cons":"",
   "BuildSize":"",
   "PlotSize":"",
   "Licence":"",
   "LicenceExpiryDate":null,
   "Location":[
      {
         "Children":[
            {
               "Children":[
                  {
                     "Children":[

                     ],
                     "Id":8848,
                     "Name":"Golf Del Sur"
                  }
               ],
               "Id":1388,
               "Name":"Tenerife"
            }
         ],
         "Id":-1,
         "Name":null
      }
   ],
   "TrustPilotTag":"",
   "SEOTitle":"Villa Mountain View",
   "SEOKeywords":"",
   "SEODescription":"Villa Mountain View",
   "KeySafeCode":null,
   "WifiCode":null,
   "OwnersCode":null,
   "OfficeCode":null,
   "CheckInTimeFrom":null,
   "CheckInTimeTo":null,
   "CheckOutTimeUntil":null,
   "Attributes":{
      "Property Type":[
         {
            "Id":1368,
            "Name":"Villa"
         }
      ],
      "Bedrooms":[
         {
            "Id":1325,
            "Name":"4"
         }
      ],
      "Bathrooms":[
         {
            "Id":1381,
            "Name":"5"
         }
      ],
      "Sleeps":[
         {
            "Id":1195,
            "Name":"8"
         }
      ],
      "Bedroom Types":[
         {
            "Id":7048,
            "Name":"1 Kingsize"
         },
         {
            "Id":7047,
            "Name":"1 Double bed"
         },
         {
            "Id":7060,
            "Name":"4 x Twin Beds"
         }
      ],
      "Theme":[
         {
            "Id":1237,
            "Name":"Golf"
         },
         {
            "Id":1238,
            "Name":"Family"
         },
         {
            "Id":1239,
            "Name":"Luxury"
         }
      ],
      "Distances":[
         {
            "Id":1320,
            "Name":"Walking Distance to Bars/Restaurants"
         },
         {
            "Id":1321,
            "Name":"Walking Distance to Supermarket"
         },
         {
            "Id":1323,
            "Name":"Walking Distance to Golf Club House"
         }
      ],
      "Amenities":[
         {
            "Id":1249,
            "Name":"BBQ"
         },
         {
            "Id":1251,
            "Name":"Internet Access"
         },
         {
            "Id":1252,
            "Name":"DVD Player"
         },
         {
            "Id":1253,
            "Name":"Stereo System"
         },
         {
            "Id":1254,
            "Name":"Air Conditioning"
         },
         {
            "Id":1257,
            "Name":"Jacuzzi Bath"
         },
         {
            "Id":1265,
            "Name":"Wi-Fi"
         },
         {
            "Id":4095,
            "Name":"Full UK TV- ie BBC \u0026 Itv Etc"
         },
         {
            "Id":6098,
            "Name":"Flat Screen TV"
         },
         {
            "Id":5837,
            "Name":"Garden Furniture"
         },
         {
            "Id":8860,
            "Name":"Cot Available"
         },
         {
            "Id":8861,
            "Name":"High Chair"
         },
         {
            "Id":5905,
            "Name":"Safe"
         }
      ],
      "Kitchen Amenities":[
         {
            "Id":5840,
            "Name":"Fridge"
         },
         {
            "Id":5841,
            "Name":"Fridge/Freezer"
         },
         {
            "Id":1256,
            "Name":"Washing Machine"
         },
         {
            "Id":5833,
            "Name":"Microwave"
         },
         {
            "Id":1255,
            "Name":"Dishwasher"
         },
         {
            "Id":5835,
            "Name":"Cooker \u0026 Hob"
         },
         {
            "Id":5859,
            "Name":"Coffee Machine"
         },
         {
            "Id":5834,
            "Name":"Toaster \u0026 Kettle"
         },
         {
            "Id":5836,
            "Name":"Iron \u0026 Board"
         }
      ],
      "Living Area":[
         {
            "Id":8857,
            "Name":"Seating for 8 People"
         }
      ],
      "Activities":[
         {
            "Id":1279,
            "Name":"Golf"
         },
         {
            "Id":1287,
            "Name":"Spa Treatments"
         },
         {
            "Id":1289,
            "Name":"Tennis"
         },
         {
            "Id":1290,
            "Name":"Waterpark"
         },
         {
            "Id":5826,
            "Name":"Restaurants"
         },
         {
            "Id":5827,
            "Name":"Bars"
         },
         {
            "Id":5829,
            "Name":"Nightlife"
         },
         {
            "Id":5830,
            "Name":"Supermarkets"
         },
         {
            "Id":5831,
            "Name":"Shopping"
         },
         {
            "Id":5832,
            "Name":"Health Facilities"
         }
      ],
      "Suitability":[
         {
            "Id":1294,
            "Name":"Children Welcome"
         },
         {
            "Id":1296,
            "Name":"Elderly Friendly Properties"
         },
         {
            "Id":1297,
            "Name":"Ideal for Wheelchair access"
         }
      ],
      "Swimming Pool":[
         {
            "Id":1410,
            "Name":"Private"
         },
         {
            "Id":1145,
            "Name":"Heated"
         },
         {
            "Id":1228,
            "Name":"Jacuzzi (private)"
         }
      ],
      "Local Area":[
         {
            "Id":9247,
            "Name":"Local Shop"
         },
         {
            "Id":9256,
            "Name":"Hair Dressers"
         },
         {
            "Id":9250,
            "Name":"Marina"
         },
         {
            "Id":9252,
            "Name":"Doctor / Medical Centre"
         }
      ],
      "Nearest Airport":[
         {
            "Id":1200,
            "Name":"Tenerife South"
         }
      ],
      "Security Deposit Required":[
         {
            "Id":1406,
            "Name":"£300 GBP"
         }
      ],
      "Rental Agreement Type":[
         {
            "Id":1408,
            "Name":"Guaranteed Rental"
         }
      ]
   },
   "Rooms":[
      {
         "Sleeps":null,
         "RoomNumbers":[

         ],
         "Id":10360,
         "NodeName":"Bedroom1",
         "Name":"",
         "Description":"",
         "Amenities":[

         ],
         "Type":0,
         "Floor":null
      },
      {
         "Sleeps":null,
         "RoomNumbers":[

         ],
         "Id":10361,
         "NodeName":"Bedroom2",
         "Name":"",
         "Description":"",
         "Amenities":[

         ],
         "Type":0,
         "Floor":null
      },
      {
         "Sleeps":null,
         "RoomNumbers":[

         ],
         "Id":10362,
         "NodeName":"Bedroom3",
         "Name":"",
         "Description":"",
         "Amenities":[

         ],
         "Type":0,
         "Floor":null
      },
      {
         "Sleeps":null,
         "RoomNumbers":[

         ],
         "Id":10363,
         "NodeName":"Bedroom4",
         "Name":"",
         "Description":"",
         "Amenities":[

         ],
         "Type":0,
         "Floor":null
      }
   ],
   "Distances":[

   ],
   "Images":[
      {
         "Id":"11543",
         "Name":"AH759 Terrace",
         "Source":"http://azores-dev5.iprostage.com/media/1578868/AH759-Terrace.jpg"
      },
      {
         "Id":"11533",
         "Name":"AH759 Bath 1",
         "Source":"http://azores-dev5.iprostage.com/media/1578778/AH759-Bath-1.jpg"
      },
      {
         "Id":"11534",
         "Name":"AH759 Bath",
         "Source":"http://azores-dev5.iprostage.com/media/1578787/AH759-Bath.jpg"
      },
      {
         "Id":"11535",
         "Name":"AH759 Dining",
         "Source":"http://azores-dev5.iprostage.com/media/1578796/AH759-Dining.jpg"
      },
      {
         "Id":"11536",
         "Name":"AH759 Double 1",
         "Source":"http://azores-dev5.iprostage.com/media/1578805/AH759-Double-1.jpg"
      },
      {
         "Id":"11537",
         "Name":"AH759 Double 2",
         "Source":"http://azores-dev5.iprostage.com/media/1578814/AH759-Double-2.jpg"
      },
      {
         "Id":"11538",
         "Name":"AH759 Double",
         "Source":"http://azores-dev5.iprostage.com/media/1578823/AH759-Double.jpg"
      },
      {
         "Id":"11540",
         "Name":"AH759 Golf Views",
         "Source":"http://azores-dev5.iprostage.com/media/1578841/AH759-Golf-Views.jpg"
      },
      {
         "Id":"11539",
         "Name":"AH759 Exterior",
         "Source":"http://azores-dev5.iprostage.com/media/1578832/AH759-Exterior.jpg"
      },
      {
         "Id":"11541",
         "Name":"AH759 Kitchen",
         "Source":"http://azores-dev5.iprostage.com/media/1578850/AH759-Kitchen.jpg"
      },
      {
         "Id":"11542",
         "Name":"AH759 Lounge",
         "Source":"http://azores-dev5.iprostage.com/media/1578859/AH759-Lounge.jpg"
      }
   ],
   "Reviews":null,
   "AssignedContacts":null,
   "AssignedContacts": [
        {
            "EnableAlerts": false,
            "AlertEmailTemplateId": -1,
            "ContactId": 2,
            "ContactType": "Housekeeper",
            "Title": "Mrs",
            "FirstName": "Hannah",
            "LastName": "Cleaner",
            "Email": "hannah@example.com",
            "Email1": "",
            "Email2": "",
            "Mobile": "",
            "AltPhone": "",
            "Telephone": "",
            "Address": "",
            "Address1": "",
            "Postcode": ".",
            "County": "",
            "City": ".",
            "Country": "",
            "CompanyName": "",
            "Signature": "",
            "Source": null,
            "Comments": "",
            "ByPost": true,
            "ByEmail": true,
            "ByTelephone": true,
            "BySms": false,
            "AddedToBlacklist": false,
            "OnEmailList": false,
            "ExternalId": null,
            "IsArchived": false,
            "CommNotes": []
        }
   ],
   "FloorPlan":"",
   "Press":""
}
```
