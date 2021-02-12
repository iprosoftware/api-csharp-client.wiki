**Request Url: /apis/contact/authenticate**

* Method `POST`

* Content-Type `application/x-www-form-urlencoded`

* Payload

1. Specify "Email" in request payload to provide email address
2. Specify "Password" in request payload to provide password

## How to implement

This API endpoint is used to validate a guest using your own checkout pages, the guest can provide their email and password and the API will validate that they have an account and the details match.  You can then process the booking against an existing contactID to keep everything in sync.

_Success response:_
```json
{
  Success: true,
  Contact: contact_object,
  Message: ""
}
```

_Contact object_
```json
{
"Id": 68,
"CompanyId": 1,
"FullName": "Ipro Software",
"Country": "United Kingdom",
"Title": "",
"FirstName": "Ipro",
"LastName": "Software",
"Language": null,
"Email": "info@ipro-software.com",
"EmailAlt": "",
"EmailAlt1": "",
"Telephone": "",
"TelephoneAlt": "",
"Mobile": "",
"Postcode": ".123",
"Address": "17 Bolts Croft",
"StreetName": "",
"TownCity": ".test",
"CountyArea": "Wiltshire",
"CountryCode": "GB",
"CompanyName": "iPro Holidays",
}
```

_Error response:_

```json
{
  Success: false,
  Contact: null,
  Message: "Error description"
}
```