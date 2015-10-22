## 1. Sources

**Request Url: /apis/sources**

_Response:_ 

```json
[
  {
    "Id": 64,
    "Name": "Airbnb"
  },
  {
    "Id": 66,
    "Name": "Azure Holidays"
  },
  {
    "Id": 63,
    "Name": "Booking.com"
  },
  {
    "Id": 56,
    "Name": "Carmen Leon"
  },
  {
    "Id": 25,
    "Name": "Family / Friends"
  },
  {
    "Id": 4,
    "Name": "Holiday Lettings"
  },
  {
    "Id": 5,
    "Name": "Holiday Rentals"
  },
  {
    "Id": 65,
    "Name": "Holiday Velvet"
  },
  {
    "Id": 67,
    "Name": "I-Pro test"
  },
  {
    "Id": 58,
    "Name": "Own Website"
  },
  {
    "Id": 59,
    "Name": "Owner Staying"
  },
  {
    "Id": 11,
    "Name": "Owners Direct"
  },
  {
    "Id": 24,
    "Name": "Referral"
  },
  {
    "Id": 21,
    "Name": "Returning Guest"
  },
  {
    "Id": 1,
    "Name": "Search Engine"
  },
  {
    "Id": 57,
    "Name": "Tanya Wanless"
  },
  {
    "Id": 12,
    "Name": "The Holiday Let"
  },
  {
    "Id": 62,
    "Name": "Vanity Fair"
  }
]

```

## 2. Booking Rules

**Request Url: /apis/bookingrules**

_Response:_

```json
{
  "ChangeoverDays": [
    {
      "Id": 8291,
      "Name": "Global Rule",
      "AllowedArrivalDays": [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday",
        "Saturday",
        "Sunday"
      ],
      "AllowedDepartureDays": [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday",
        "Saturday",
        "Sunday"
      ],
      "InvalidArrivalDayWarning": "",
      "InvalidDepartureDayWarning": "",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10252,
      "Name": "Sat - Sat",
      "AllowedArrivalDays": [
        "Saturday"
      ],
      "AllowedDepartureDays": [
        "Saturday"
      ],
      "InvalidArrivalDayWarning": "Changeover day for this property is sat to sat",
      "InvalidDepartureDayWarning": "Changeover day for this property is sat to sat",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10253,
      "Name": "Mon - Fri - Mon",
      "AllowedArrivalDays": [
        "Monday",
        "Friday"
      ],
      "AllowedDepartureDays": [
        "Monday",
        "Friday"
      ],
      "InvalidArrivalDayWarning": "Changeover days are mon or fri",
      "InvalidDepartureDayWarning": "Changeover days are mon or fri",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10456,
      "Name": "Mon/Tue - Thu/Fri",
      "AllowedArrivalDays": [
        "Monday",
        "Tuesday",
        "Friday"
      ],
      "AllowedDepartureDays": [
        "Monday",
        "Thursday",
        "Friday"
      ],
      "InvalidArrivalDayWarning": "Arrival days are Monday, Tuesday and Friday",
      "InvalidDepartureDayWarning": "Departure days are Monday, Thursday and Friday",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10678,
      "Name": "Mon - Fri",
      "AllowedArrivalDays": [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday"
      ],
      "AllowedDepartureDays": [
        "Monday",
        "Tuesday",
        "Wednesday",
        "Thursday",
        "Friday"
      ],
      "InvalidArrivalDayWarning": "No arrivals on Saturday or Sunday",
      "InvalidDepartureDayWarning": "No departs on the weekend",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10712,
      "Name": "Tue - Tue",
      "AllowedArrivalDays": [
        "Tuesday"
      ],
      "AllowedDepartureDays": [
        "Tuesday"
      ],
      "InvalidArrivalDayWarning": "",
      "InvalidDepartureDayWarning": "",
      "Blocks": [
        
      ]
    },
    {
      "Id": 10725,
      "Name": "Fri - Fri",
      "AllowedArrivalDays": [
        "Friday"
      ],
      "AllowedDepartureDays": [
        "Friday"
      ],
      "InvalidArrivalDayWarning": "",
      "InvalidDepartureDayWarning": "",
      "Blocks": [
        
      ]
    }
  ],
  "MinimumLengthOfStays": [
    {
      "Id": 8289,
      "Name": "Global Rule",
      "Nights": 7,
      "Message": "The minimum number of nights stay for this property is 7"
    },
    {
      "Id": 10111,
      "Name": "1 Night",
      "Nights": 1,
      "Message": ""
    },
    {
      "Id": 10455,
      "Name": "3 Nights",
      "Nights": 3,
      "Message": "3 Night Minimum Stay"
    },
    {
      "Id": 10251,
      "Name": "30 Nights",
      "Nights": 30,
      "Message": "minimum stay is 30 nights"
    },
    {
      "Id": 10688,
      "Name": "5 nights",
      "Nights": 5,
      "Message": ""
    },
    {
      "Id": 10826,
      "Name": "10 Days",
      "Nights": 10,
      "Message": ""
    }
  ],
  "ShortBreakSupplements": [
    
  ]
}

```

## 3. Booking Tags

**Request Url: /apis/bookingtags**

_Response:_

```json

[
  {
    "Id": 1,
    "Name": "Family"
  },
  {
    "Id": 2,
    "Name": "Corporate"
  },
  {
    "Id": 3,
    "Name": "Couples"
  },
  {
    "Id": 4,
    "Name": "Multi Property"
  },
  {
    "Id": 5,
    "Name": "Repeat Guest"
  },
  {
    "Id": 6,
    "Name": "Book Transfer"
  },
  {
    "Id": 7,
    "Name": "Contractor"
  },
  {
    "Id": 8,
    "Name": "Owner Booking"
  },
  {
    "Id": 9,
    "Name": "Complaint raised"
  }
]

```
## 4. Locations

**Request Url: /apis/locations**

_Response:_

```json
[
  {
    "Id": "1388",
    "Name": "Tenerife",
    "Children": [
      {
        "Id": "1664",
        "Name": "Costa Adeje",
        "Children": [
          
        ]
      },
      {
        "Id": "8848",
        "Name": "Golf Del Sur",
        "Children": [
          
        ]
      },
      {
        "Id": "8863",
        "Name": "Amarilla Golf",
        "Children": [
          
        ]
      },
      {
        "Id": "8866",
        "Name": "Garagacho",
        "Children": [
          
        ]
      },
      {
        "Id": "8880",
        "Name": "Las Galletas",
        "Children": [
          
        ]
      },
      {
        "Id": "9194",
        "Name": "El Medano",
        "Children": [
          
        ]
      }
    ]
  },
  {
    "Id": "10756",
    "Name": "Mallorca",
    "Children": [
      
    ]
  }
]
```
