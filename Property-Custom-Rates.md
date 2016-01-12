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

[{
	"Id": 3374,
	"Month": "2016-01",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-01-01",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-01-08",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-01-15",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-01-22",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-01-29",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}]
}, {
	"Id": 3375,
	"Month": "2016-02",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-02-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-02-05",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-02-12",
		"Amount": {
			"5": "2570",
			"6": "2650",
			"7": "3450",
			"8": "2200"
		}
	}, {
		"WeekCommencing": "2016-02-19",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-02-26",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}]
}, {
	"Id": 3376,
	"Month": "2016-03",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-03-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-03-04",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-03-11",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-03-18",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-03-25",
		"Amount": {
			"5": "2570",
			"6": "2650",
			"7": "3450",
			"8": "2200"
		}
	}]
}, {
	"Id": 3377,
	"Month": "2016-04",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-04-01",
		"Amount": {
			"5": "2570",
			"6": "2650",
			"7": "3450",
			"8": "2200"
		}
	}, {
		"WeekCommencing": "2016-04-08",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-04-15",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-04-22",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-04-29",
		"Amount": {
			"5": "2570",
			"6": "2650",
			"7": "3450",
			"8": "2200"
		}
	}]
}, {
	"Id": 3378,
	"Month": "2016-05",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-05-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "3450",
			"8": "2200"
		}
	}, {
		"WeekCommencing": "2016-05-06",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-05-13",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-05-20",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-05-27",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}]
}, {
	"Id": 3379,
	"Month": "2016-06",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-06-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-06-03",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-06-10",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-06-17",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-06-24",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}]
}, {
	"Id": 3380,
	"Month": "2016-07",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-07-01",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-07-08",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-07-15",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-07-22",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-07-29",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}]
}, {
	"Id": 3381,
	"Month": "2016-08",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-08-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-08-05",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-08-12",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-08-19",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-08-26",
		"Amount": {
			"5": "2650",
			"6": "2750",
			"7": "3800",
			"8": ""
		}
	}]
}, {
	"Id": 3382,
	"Month": "2016-09",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-09-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-09-02",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-09-09",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-09-16",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-09-23",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}]
}, {
	"Id": 3383,
	"Month": "2016-10",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-10-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-10-07",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-10-14",
		"Amount": {
			"5": "2050",
			"6": "2200",
			"7": "3150",
			"8": "1700"
		}
	}, {
		"WeekCommencing": "2016-10-21",
		"Amount": {
			"5": "2570",
			"6": "2650",
			"7": "3450",
			"8": "2200"
		}
	}, {
		"WeekCommencing": "2016-10-28",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}]
}, {
	"Id": 3384,
	"Month": "2016-11",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-11-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-11-04",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-11-11",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-11-18",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-11-25",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}]
}, {
	"Id": 3385,
	"Month": "2016-12",
	"Notes": "",
	"WeekPriceList": [{
		"WeekCommencing": "2016-12-01",
		"Amount": {
			"5": "",
			"6": "",
			"7": "",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-12-02",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-12-09",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-12-16",
		"Amount": {
			"5": "1680",
			"6": "1780",
			"7": "2400",
			"8": "1400"
		}
	}, {
		"WeekCommencing": "2016-12-23",
		"Amount": {
			"5": "",
			"6": "",
			"7": "5450",
			"8": ""
		}
	}, {
		"WeekCommencing": "2016-12-30",
		"Amount": {
			"5": "",
			"6": "",
			"7": "5350",
			"8": ""
		}
	}]
}]

```