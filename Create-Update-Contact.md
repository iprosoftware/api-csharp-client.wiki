**Request Url: /apis/contacts?contactId= **

_Request Body:_

```
Title=Mr&FirstName=John&LastName=Green&Email=test%40gmail.com&EmailAlt=test1%40gmail.com&EmailAlt1=test2%40gmail.com&Telephone=123456&TelephoneAlt=123456&Mobile=123456&Postcode=1234AA&Address=Address1&StreetName=Address2&TownCity=City&CountyArea=CountyArea&CountryCode=GB&CompanyName=CompanyName&Comments=Comments&TypeId=2&DoNotMail=True&DoNotEmail=True&DoNotPhone=True&OnEmailList=True&Commision=10&Balance=10&Retainer=10&BrandId=1
```

- Query:
    * contactId - ID of updating contact, if you create new contact, contactId must be empty  
- Body: 
    * ``TypeId`` See https://github.com/ipro-software/api-csharp-client/wiki/Contact-Types
    * Title
    * FirstName
    * LastName
    * Email
    * EmailAlt
    * EmailAlt1
    * Telephone
    * TelephoneAlt
    * Mobile
    * Postcode
    * Address
    * StreetName
    * TownCity
    * CountyArea
    * CountryCode
    * CompanyName
    * Comments
    * DoNotMail
    * DoNotEmail
    * DoNotPhone
    * OnEmailList
    * Commision
    * Balance
    * Retainer
    * BrandId


_Response:_

```json
{
  "Success": true,
  "ContactId": 4590,
  "CompanyId": 4321
}
```