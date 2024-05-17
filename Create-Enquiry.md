**Request Url: /apis/enquiry**

_Request Body:_

```
firstname=Dayi&lastname=Chen&propertyids=8849,8862&startdate=2015-11-23&enddate=2015-11-30&days=&budget=&mobile=13599927367&phone=&email=dayi@ipro-software.com&adults=2&children=1&source=&comments=Test from iPro&createdate=2015-10-23T09:49:17.0365971Z&currency=EUR&BrandId=1&infants=0&pets=1&NatureOfStay=&Notes=&SendEmail=true
```

_Response:_

```json
{
  "Id": 4373,
  "Adults": 2,
  "Children": 1,
  "Infants", "1",
  "Pets": "1",
  "Budget": null,
  "Comments": "Test from iPro",
  "Notes": "Added from website IP 123.6.6.6.1 07/07/2020 14:53",
  "Days": null,
  "Email": "dayi@ipro-software.com",
  "StartDate": "2015-11-23",
  "EndDate": "2015-11-30",
  "FullName": "Dayi Chen",
  "Mobile": "13599927367",
  "Phone": null,
  "Properties": [
    "8849",
    "8862"
  ],
  "CreateDate": "2015-10-23T09:49:17.0365971Z",
  "Currency": "€",
  "NatureOfStay": "Birthday"
}
```