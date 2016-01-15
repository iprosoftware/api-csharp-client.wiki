**Request Url: /apis/property/{propertyid}/customrates**

* `propertyId` is the property id, it is integer.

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

{
	"AvailabilityNotes": "\u003cp\u003eOur prices and availability for The Yard in Gloucestershire are shown below. Please note that The Yard is suitable for families only. We\u0027d love to help so do call us on 01242 235151 or send us an email to hello@kateandtoms.com.\u003c/p\u003e\n",
	"Rates": [{
		"Id": 3414,
		"Month": "2016-01",
		"Notes": "*Newly launched house - book now for launch prices. Discover the Cotswolds ",
		"WeekPriceList": [{
			"WeekCommencing": "2016-01-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-01-08",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-01-15",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-01-22",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-01-29",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}]
	}, {
		"Id": 3415,
		"Month": "2016-02",
		"Notes": "* Newly launched house - book now for launch prices. Get the family together and head for the Malvern Hills. ** October Half Term launch offers - launch prices for limited time.",
		"WeekPriceList": [{
			"WeekCommencing": "2016-02-01",
			"Amount": {
				"7": "250",
				"6": "-1",
				"8": "500",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-02-05",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-02-12",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-02-19",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-02-26",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}]
	}, {
		"Id": 3416,
		"Month": "2016-03",
		"Notes": "* Christmas launch offer price - an ideal escape for a couple or family of four",
		"WeekPriceList": [{
			"WeekCommencing": "2016-03-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "-1",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-03-04",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-03-11",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "950\u0026nbsp;*",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-03-18",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-03-25",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}]
	}, {
		"Id": 3417,
		"Month": "2016-04",
		"Notes": "* 14th March Race Week Offer - complementary taxis available by prior arrangement. The Cheltenham Gold Cup takes place on Friday 18th March.",
		"WeekPriceList": [{
			"WeekCommencing": "2016-04-01",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-04-08",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-04-15",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-04-22",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-04-29",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "450"
			}
		}]
	}, {
		"Id": 3418,
		"Month": "2016-05",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-05-01",
			"Amount": {
				"7": "450",
				"6": "-1",
				"8": "700",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-05-06",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-05-13",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-05-20",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-05-27",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}]
	}, {
		"Id": 3419,
		"Month": "2016-06",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-06-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "-1",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-06-03",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-06-10",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-06-17",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-06-24",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}]
	}, {
		"Id": 3420,
		"Month": "2016-07",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-07-01",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-07-08",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-07-15",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-07-22",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}, {
			"WeekCommencing": "2016-07-29",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}]
	}, {
		"Id": 3421,
		"Month": "2016-08",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-08-01",
			"Amount": {
				"7": "500",
				"6": "-1",
				"8": "900",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-08-05",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}, {
			"WeekCommencing": "2016-08-12",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}, {
			"WeekCommencing": "2016-08-19",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "900",
				"5": "550"
			}
		}, {
			"WeekCommencing": "2016-08-26",
			"Amount": {
				"7": "500",
				"6": "550",
				"8": "700",
				"5": "550"
			}
		}]
	}, {
		"Id": 3422,
		"Month": "2016-09",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-09-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "-1",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-09-02",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-09-09",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-09-16",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-09-23",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "450"
			}
		}]
	}, {
		"Id": 3423,
		"Month": "2016-10",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-10-01",
			"Amount": {
				"7": "450",
				"6": "-1",
				"8": "700",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-10-07",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-10-14",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}, {
			"WeekCommencing": "2016-10-21",
			"Amount": {
				"7": "450",
				"6": "500",
				"8": "700",
				"5": "500"
			}
		}, {
			"WeekCommencing": "2016-10-28",
			"Amount": {
				"7": "350",
				"6": "450",
				"8": "650",
				"5": "450"
			}
		}]
	}, {
		"Id": 3424,
		"Month": "2016-11",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-11-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "-1",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-11-04",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-11-11",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-11-18",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-11-25",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}]
	}, {
		"Id": 3425,
		"Month": "2016-12",
		"Notes": "",
		"WeekPriceList": [{
			"WeekCommencing": "2016-12-01",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "-1",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-12-02",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-12-09",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-12-16",
			"Amount": {
				"7": "250",
				"6": "350",
				"8": "500",
				"5": "350"
			}
		}, {
			"WeekCommencing": "2016-12-23",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "850",
				"5": "-1"
			}
		}, {
			"WeekCommencing": "2016-12-30",
			"Amount": {
				"7": "-1",
				"6": "-1",
				"8": "850",
				"5": "-1"
			}
		}]
	}]
}

```