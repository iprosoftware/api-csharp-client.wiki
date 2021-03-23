**Request Url: /apis/properties/lastupdated?lastUpdated={time}**

* `lastUpdated` is the time in minutes.

Returns a list of properties where the property details have been recently updated.  The list will show if either the property details or rates have been updated in the number of minutes specified.

Based on your requirement of instant book online bookings, you should setup your CRON job to check every minute and then call the following /apis/properties/lastupdated?lastUpdated=1

We will expect you to log the success of the API, if for whatever your CRON job fails you should track 'Last Success'.  If this was 30 minutes ago, then the next time you should call /apis/properties/lastupdated?lastUpdated=30 this will then check for all changes in the last 30 minutes and ensure your website or app is 100% up to date.

From the JSON results, you will then need to call either the propertyDetail endpoint or propertyRates endpoint.

_Response:_

```json
[
    {"PropertyId":7858,"Details":{"Rates":"No","PropertyDetails":"Yes"}},
    {"PropertyId":7864,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}},
    {"PropertyId":7902,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}}
]
```