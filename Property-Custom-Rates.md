**Request Url: /apis/property/{propertyid}/customrates**

* You can set `If-Modified-Since` in the request headers. This should be UTC date time.
If the data is not modified since that date, we will return status code 304 (NotModified) and empty body.

* `latestRates` if set "today", this call will show all rates after this date and rates from the nearest season.

* In the `Amount` field, the key is the pricing group type:

+ 1 | 1 night weekend
+ 2 | 1 night midweek CV
+ 3 | 1 night event
+ 4 | 2 night midweek
+ 5 | 2 night weekend
+ 6 | 3 night weekend
+ 7 | Week
+ 8 | Midweek
+ 9 | 5 nights
+ 10 | 2 night weekend WV
+ 11 | 3 night weekend WV
+ 12 | Week WV
+ 13 | Midweek WV

_Response:_

```json

[{
	"Id": 1,
	"Month": "2015-12",
        "Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2015-12-04",
		"Amount": {
			"5": "2450",
			"6": "2450",
			"8": "2250",
			"7": "3950",
			"9": "-1"
		}
	}, {
		"WeekCommencing": "2015-12-11",
		"Amount": {
			"5": "2450",
			"6": "2450",
			"8": "2250",
			"7": "3950",
			"9": "-1"
		}
	}, {
		"WeekCommencing": "2015-12-18",
		"Amount": {
			"5": "2450",
			"6": "2450",
			"8": "2250",
			"7": "3950",
			"9": "4000"
		}
	}, {
		"WeekCommencing": "2015-12-25",
		"Amount": {
			"5": "2450",
			"6": "2450",
			"8": "2250",
			"7": "3950",
			"9": "4000"
		}
	}]
}]

```