_Request:_

* Url `/apis/property/{propertyid}/reviews?index=1&size=15`

* Parameter `propertyid` is the property id, it is integer

* Method `GET`

_Response:_

```json
{
  "PropertyId": 8848,
  "PropertyName": "Casa Jade",
  "AverageRating": "4.5/5",
  "TotalCount": 2,
  "TotalPages": 1,
  "Items": [
    {
      "ReviewId": 8899,
      "RatingScore": "4.5/5",
      "ReviewTitle": "Superb property",
      "ReviewDetail": "A wonderful holiday in perfect surroundings",
      "ReviewDate": "2019-09-11T06:48:24",
      "GuestName": "Andrew Jones",
      "ManagementComments": "Excellent feeedback thank you",
      "Published": true
    },
    {
      "ReviewId": 8899,
      "RatingScore": "4.5/5",
      "ReviewTitle": "Superb property",
      "ReviewDetail": "A wonderful holiday in perfect surroundings",
      "ReviewDate": "2019-09-11T06:48:24",
      "GuestName": "Andrew Jones",
      "ManagementComments": "Excellent feeedback thank you",
      "Published": true
    }
  ]
}
```
