_Request:_

* Url `/apis/statement/{ownerid}/statements?index=1&size=15&from=2019-01-01&to=2019-11-30`

* Parameter `ownerid` is the property owner id, it is integer

* Parameter `from` is the statement cleared date from

* Parameter `to` is the statement cleared date to

* Method `GET`

_Response:_

```json
{
  "OwnerId": 3114,
  "Statements": [
    {
      "Amount": 1310,
      "CurrencySymbol": "€",
      "FileUrl": "/services/statement/download/75"
    },
    {
      "Amount": 5291,
      "CurrencySymbol": "€",
      "FileUrl": "/services/statement/download/106"
    }
  ],
  "AnnualStatements": [
    {
      "Amount": 6601,
      "CurrencySymbol": "€",
      "FileUrl": "/services/annualstatement/download?CompanyId=3114&From=2019-06-11&To=2019-10-05"
    }
  ]
}
```
