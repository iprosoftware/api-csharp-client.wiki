**Request Url: /apis/amenities**

* You can set `If-Modified-Since` in the request headers. This should be UTC date time.
If the data is not modified since that date, we will return status code 304 (NotModified) and empty body.

_Response:_

```json
[
  {
    "Name": "Property Type",
    "Values": [
      {
        "Id": 1368,
        "Name": "Villa"
      },
      {
        "Id": 1370,
        "Name": "Apartment"
      },
      {
        "Id": 4093,
        "Name": "Penthouse Apartment"
      },
      {
        "Id": 4094,
        "Name": "Penthouse Duplex"
      },
      {
        "Id": 4294,
        "Name": "Town House"
      },
      {
        "Id": 10110,
        "Name": "B \u0026 B"
      },
      {
        "Id": 10268,
        "Name": "Serviced Apartment"
      },
      {
        "Id": 10683,
        "Name": "Cottage"
      }
    ]
  },
  {
    "Name": "Theme",
    "Values": [
      {
        "Id": 1237,
        "Name": "Golf"
      },
      {
        "Id": 1238,
        "Name": "Family"
      },
      {
        "Id": 1239,
        "Name": "Luxury"
      },
      {
        "Id": 1241,
        "Name": "Beach"
      },
      {
        "Id": 1242,
        "Name": "City"
      },
      {
        "Id": 1243,
        "Name": "Quiet"
      },
      {
        "Id": 1244,
        "Name": "Good Nightlife"
      }
    ]
  },
  {
    "Name": "Distances",
    "Values": [
      {
        "Id": 1319,
        "Name": "Walking Distance to Beach"
      },
      {
        "Id": 1320,
        "Name": "Walking Distance to Bars/Restaurants"
      },
      {
        "Id": 1321,
        "Name": "Walking Distance to Supermarket"
      },
      {
        "Id": 1322,
        "Name": "Walking Distance to Town Centre"
      },
      {
        "Id": 1323,
        "Name": "Walking Distance to Golf Club House"
      },
      {
        "Id": 9253,
        "Name": "Walking Distance to Taxi Rank"
      },
      {
        "Id": 9254,
        "Name": "Walking Distance to Bus Stop"
      },
      {
        "Id": 9255,
        "Name": "Walking Distance to Bowling Green"
      }
    ]
  },
  {
    "Name": "Amenities",
    "Values": [
      {
        "Id": 1249,
        "Name": "BBQ"
      },
      {
        "Id": 1250,
        "Name": "SKY - Satellite TV"
      },
      {
        "Id": 1251,
        "Name": "Internet Access"
      },
      {
        "Id": 1252,
        "Name": "DVD Player"
      },
      {
        "Id": 1253,
        "Name": "Stereo System"
      },
      {
        "Id": 1254,
        "Name": "Air Conditioning"
      },
      {
        "Id": 1257,
        "Name": "Jacuzzi Bath"
      },
      {
        "Id": 1258,
        "Name": "Sea Views"
      },
      {
        "Id": 1259,
        "Name": "Pool table"
      },
      {
        "Id": 1260,
        "Name": "Table Tennis"
      },
      {
        "Id": 1261,
        "Name": "Games Console"
      },
      {
        "Id": 1262,
        "Name": "Central Heating"
      },
      {
        "Id": 1263,
        "Name": "Tennis Court"
      },
      {
        "Id": 1265,
        "Name": "Wi-Fi"
      },
      {
        "Id": 4095,
        "Name": "Full UK TV- ie BBC \u0026 Itv Etc"
      },
      {
        "Id": 6098,
        "Name": "Flat Screen TV"
      },
      {
        "Id": 8856,
        "Name": "WiFi Nearby"
      },
      {
        "Id": 5837,
        "Name": "Garden Furniture"
      },
      {
        "Id": 8860,
        "Name": "Cot Available"
      },
      {
        "Id": 8861,
        "Name": "High Chair"
      },
      {
        "Id": 5843,
        "Name": "Sofa Bed"
      },
      {
        "Id": 5904,
        "Name": "Garage"
      },
      {
        "Id": 5905,
        "Name": "Safe"
      },
      {
        "Id": 6047,
        "Name": "Piano"
      },
      {
        "Id": 6066,
        "Name": "ipod Docking Station"
      }
    ]
  },
  {
    "Name": "Kitchen Amenities",
    "Values": [
      {
        "Id": 5840,
        "Name": "Fridge"
      },
      {
        "Id": 5841,
        "Name": "Fridge/Freezer"
      },
      {
        "Id": 1256,
        "Name": "Washing Machine"
      },
      {
        "Id": 5833,
        "Name": "Microwave"
      },
      {
        "Id": 1255,
        "Name": "Dishwasher"
      },
      {
        "Id": 6065,
        "Name": "Dryer"
      },
      {
        "Id": 5835,
        "Name": "Cooker \u0026 Hob"
      },
      {
        "Id": 5859,
        "Name": "Coffee Machine"
      },
      {
        "Id": 5834,
        "Name": "Toaster \u0026 Kettle"
      },
      {
        "Id": 5836,
        "Name": "Iron \u0026 Board"
      }
    ]
  },
  {
    "Name": "Living Area",
    "Values": [
      {
        "Id": 9223,
        "Name": "Seating for 2 People"
      },
      {
        "Id": 9224,
        "Name": "Seating for 3 People"
      },
      {
        "Id": 7057,
        "Name": "Seating for 4 People"
      },
      {
        "Id": 7058,
        "Name": "Seating for 5 People"
      },
      {
        "Id": 7059,
        "Name": "Seating for 6 People"
      },
      {
        "Id": 8857,
        "Name": "Seating for 8 People"
      },
      {
        "Id": 8858,
        "Name": "Seating for 10 People"
      },
      {
        "Id": 8859,
        "Name": "Seating for 12 People +"
      }
    ]
  },
  {
    "Name": "Bedroom Types",
    "Values": [
      {
        "Id": 7048,
        "Name": "1 Kingsize"
      },
      {
        "Id": 7053,
        "Name": "2 Kingsize beds"
      },
      {
        "Id": 9679,
        "Name": "3 Kingsize Beds"
      },
      {
        "Id": 9680,
        "Name": "4 Kingsize Beds"
      },
      {
        "Id": 7047,
        "Name": "1 Double bed"
      },
      {
        "Id": 7049,
        "Name": "2 Double beds"
      },
      {
        "Id": 7051,
        "Name": "3 Double beds"
      },
      {
        "Id": 7052,
        "Name": "4 double beds"
      },
      {
        "Id": 8645,
        "Name": "Single bed"
      },
      {
        "Id": 7054,
        "Name": "Twin beds"
      },
      {
        "Id": 7055,
        "Name": "2 x Twin beds"
      },
      {
        "Id": 7060,
        "Name": "4 x Twin Beds"
      }
    ]
  },
  {
    "Name": "Bedrooms",
    "Values": [
      {
        "Id": 1185,
        "Name": "1"
      },
      {
        "Id": 1186,
        "Name": "2"
      },
      {
        "Id": 1187,
        "Name": "3"
      },
      {
        "Id": 1325,
        "Name": "4"
      },
      {
        "Id": 1326,
        "Name": "5"
      },
      {
        "Id": 1327,
        "Name": "6"
      },
      {
        "Id": 1328,
        "Name": "7"
      },
      {
        "Id": 1329,
        "Name": "8"
      }
    ]
  },
  {
    "Name": "Activities",
    "Values": [
      {
        "Id": 1279,
        "Name": "Golf"
      },
      {
        "Id": 1280,
        "Name": "Beach"
      },
      {
        "Id": 1281,
        "Name": "Cycling"
      },
      {
        "Id": 1282,
        "Name": "Watersports"
      },
      {
        "Id": 1283,
        "Name": "Places of Interest"
      },
      {
        "Id": 1284,
        "Name": "Town Centre"
      },
      {
        "Id": 1285,
        "Name": "Motorsports"
      },
      {
        "Id": 1286,
        "Name": "Diving Snorkelling"
      },
      {
        "Id": 1287,
        "Name": "Spa Treatments"
      },
      {
        "Id": 1288,
        "Name": "Hiking/Walking/Nature Trails"
      },
      {
        "Id": 1289,
        "Name": "Tennis"
      },
      {
        "Id": 1290,
        "Name": "Waterpark"
      },
      {
        "Id": 1291,
        "Name": "Zoo"
      },
      {
        "Id": 1292,
        "Name": "Skiing \u0026 Snowboarding"
      },
      {
        "Id": 5826,
        "Name": "Restaurants"
      },
      {
        "Id": 5827,
        "Name": "Bars"
      },
      {
        "Id": 5828,
        "Name": "Clubs"
      },
      {
        "Id": 5829,
        "Name": "Nightlife"
      },
      {
        "Id": 5830,
        "Name": "Supermarkets"
      },
      {
        "Id": 5831,
        "Name": "Shopping"
      },
      {
        "Id": 5832,
        "Name": "Health Facilities"
      }
    ]
  },
  {
    "Name": "Floor level",
    "Values": [
      {
        "Id": 1346,
        "Name": "Ground"
      },
      {
        "Id": 1347,
        "Name": "1st floor"
      },
      {
        "Id": 1348,
        "Name": "2nd floor"
      },
      {
        "Id": 1349,
        "Name": "3rd Floor"
      },
      {
        "Id": 1350,
        "Name": "4th Floor"
      },
      {
        "Id": 1351,
        "Name": "5th Floor"
      },
      {
        "Id": 4090,
        "Name": "Penthouse Apartment"
      },
      {
        "Id": 4092,
        "Name": "Penthouse Duplex"
      }
    ]
  },
  {
    "Name": "Suitability",
    "Values": [
      {
        "Id": 1294,
        "Name": "Children Welcome"
      },
      {
        "Id": 9681,
        "Name": "Children Welcome over the age of 10"
      },
      {
        "Id": 1295,
        "Name": "Pets Welcome"
      },
      {
        "Id": 1296,
        "Name": "Elderly Friendly Properties"
      },
      {
        "Id": 1297,
        "Name": "Ideal for Wheelchair access"
      },
      {
        "Id": 9682,
        "Name": "Not Suitable for Wheelchairs"
      },
      {
        "Id": 1298,
        "Name": "Full Disability-Adapted Property"
      }
    ]
  },
  {
    "Name": "Bathrooms",
    "Values": [
      {
        "Id": 1377,
        "Name": "1"
      },
      {
        "Id": 1378,
        "Name": "2"
      },
      {
        "Id": 1379,
        "Name": "3"
      },
      {
        "Id": 1380,
        "Name": "4"
      },
      {
        "Id": 1381,
        "Name": "5"
      },
      {
        "Id": 1382,
        "Name": "6"
      },
      {
        "Id": 1383,
        "Name": "7"
      },
      {
        "Id": 1384,
        "Name": "8"
      }
    ]
  },
  {
    "Name": "Sleeps",
    "Values": [
      {
        "Id": 1189,
        "Name": "1"
      },
      {
        "Id": 1190,
        "Name": "2"
      },
      {
        "Id": 1191,
        "Name": "3"
      },
      {
        "Id": 1192,
        "Name": "4"
      },
      {
        "Id": 1193,
        "Name": "5"
      },
      {
        "Id": 1198,
        "Name": "6"
      },
      {
        "Id": 1194,
        "Name": "7"
      },
      {
        "Id": 1195,
        "Name": "8"
      },
      {
        "Id": 1196,
        "Name": "9"
      },
      {
        "Id": 1197,
        "Name": "10"
      },
      {
        "Id": 1334,
        "Name": "11"
      },
      {
        "Id": 1335,
        "Name": "12"
      },
      {
        "Id": 1336,
        "Name": "13"
      },
      {
        "Id": 1337,
        "Name": "14"
      },
      {
        "Id": 1338,
        "Name": "15"
      },
      {
        "Id": 1339,
        "Name": "16"
      },
      {
        "Id": 1340,
        "Name": "17"
      },
      {
        "Id": 1341,
        "Name": "18"
      },
      {
        "Id": 1342,
        "Name": "19"
      },
      {
        "Id": 1343,
        "Name": "20"
      }
    ]
  },
  {
    "Name": "Swimming Pool",
    "Values": [
      {
        "Id": 1410,
        "Name": "Private"
      },
      {
        "Id": 1145,
        "Name": "Heated"
      },
      {
        "Id": 1226,
        "Name": "Communal"
      },
      {
        "Id": 1227,
        "Name": "Plunge"
      },
      {
        "Id": 1228,
        "Name": "Jacuzzi (private)"
      },
      {
        "Id": 1229,
        "Name": "Indoor"
      },
      {
        "Id": 1230,
        "Name": "Infinity"
      }
    ]
  },
  {
    "Name": "Local Area",
    "Values": [
      {
        "Id": 9247,
        "Name": "Local Shop"
      },
      {
        "Id": 9256,
        "Name": "Hair Dressers"
      },
      {
        "Id": 9250,
        "Name": "Marina"
      },
      {
        "Id": 9252,
        "Name": "Doctor / Medical Centre"
      }
    ]
  },
  {
    "Name": "Nearest Airport",
    "Values": [
      {
        "Id": 1200,
        "Name": "Tenerife South"
      },
      {
        "Id": 1201,
        "Name": "Tenerife North"
      }
    ]
  },
  {
    "Name": "Events",
    "Values": [
      {
        "Id": 1310,
        "Name": "Stag Parties"
      },
      {
        "Id": 1311,
        "Name": "Hen Parties"
      },
      {
        "Id": 1312,
        "Name": "Wedding"
      },
      {
        "Id": 1313,
        "Name": "Honeymoon"
      },
      {
        "Id": 1314,
        "Name": "Corporate Events"
      },
      {
        "Id": 1315,
        "Name": "Golf Trip"
      },
      {
        "Id": 1316,
        "Name": "Festivals"
      }
    ]
  },
  {
    "Name": "Complex Facilities",
    "Values": [
      {
        "Id": 1267,
        "Name": "On-site Security"
      },
      {
        "Id": 1268,
        "Name": "CCTV Cameras"
      },
      {
        "Id": 1269,
        "Name": "Secure Parking"
      },
      {
        "Id": 1270,
        "Name": "Gated Community"
      },
      {
        "Id": 1271,
        "Name": "24 hour Security"
      },
      {
        "Id": 1272,
        "Name": "Lift"
      },
      {
        "Id": 1273,
        "Name": "Gym Facilities"
      },
      {
        "Id": 1274,
        "Name": "Resturant"
      },
      {
        "Id": 1275,
        "Name": "Bar"
      },
      {
        "Id": 1276,
        "Name": "Children\u0027s Playground"
      },
      {
        "Id": 1277,
        "Name": "Tennis Court"
      },
      {
        "Id": 5844,
        "Name": "Security"
      },
      {
        "Id": 5845,
        "Name": "Next to beach near ocean club"
      },
      {
        "Id": 5860,
        "Name": "Internet Access"
      },
      {
        "Id": 5861,
        "Name": "Seasonal Snack Bar"
      },
      {
        "Id": 6063,
        "Name": "Garage"
      },
      {
        "Id": 6064,
        "Name": "Intercom"
      },
      {
        "Id": 6067,
        "Name": "Paddle Tennis"
      },
      {
        "Id": 6103,
        "Name": "Covered BBQ Area"
      },
      {
        "Id": 6157,
        "Name": "Supermarket"
      },
      {
        "Id": 6158,
        "Name": "Direct Access to Beach"
      }
    ]
  },
  {
    "Name": "Security Deposit Required",
    "Values": [
      {
        "Id": 1405,
        "Name": "£200 GBP"
      },
      {
        "Id": 1406,
        "Name": "£300 GBP"
      },
      {
        "Id": 6550,
        "Name": "£400 GBP"
      },
      {
        "Id": 9621,
        "Name": "£500 GBP"
      }
    ]
  },
  {
    "Name": "Rental Agreement Type",
    "Values": [
      {
        "Id": 1408,
        "Name": "Guaranteed Rental"
      },
      {
        "Id": 1409,
        "Name": "On Request Rental"
      }
    ]
  }
]
```