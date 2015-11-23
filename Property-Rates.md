**Request Url: /apis/property/{propertyId}/rates**


We have `RateMode` with Fixed = 0, ByGroupSize = 1

`NightlyRateMode` & `MonthlyRateMode`'s value type is RateMode.

`RateGroupTypeID` can be None = 0, Nightly = 1, Weekly = 2, Monthly = 3

_Response:_

```json
[
    {
        "Id": 16629,
        "StartDate": "2017-07-09",
        "EndDate": "2017-07-15",
        "WeeklyRate": null,
        "NightlyRate": 549,
        "WeekendRate": null,
        "DiscountWeeklyRate": null,
        "DiscountWeekendRate": null,
        "DiscountNightlyRate": null,
        "DiscountMonthlyRate": null,
        "ThreeNightShortBreakRate": null,
        "FourNightShortBreakRate": null,
        "MonthlyRate": null,
        "MinimumCharge": null,
        "Currency": "£",
        "Occupancy": null,
        "OccupancyIncrement": null,
        "ExtraAdults": null,
        "ExtraChildren": null,
        "MinStay": 7,
        "ChangeoverDays": {
            "Arrival": "Any",
            "Departure": "Any"
        },
        "NightlyRateMode": 1,
        "NightlyRates": [],
        "MonthlyRateMode": 0,
        "ByLengthOfStay": false,
        "GroupSizeRates": [
            {
                "RateGroupTypeID": 1,
                "Guests": 1,
                "LengthOfStay": 2,
                "Amount": 23
            },
            {
                "RateGroupTypeID": 1,
                "Guests": 1,
                "LengthOfStay": 5,
                "Amount": 55
            }
        ]
    }
]
```