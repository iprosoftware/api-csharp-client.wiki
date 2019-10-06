_Request:_

* Url `/apis/statement/{ownerid}/statements?index=1&size=15&from=2019-01-01&to=2019-11-30`

* Parameter `ownerid` is the property owner id, it is integer

* Parameter `from` is the statement cleared date from

* Parameter `to` is the statement cleared date to

* Method `GET`

_Response:_

```json
{
  "OwnerId": 1710,
  "Statements": [
    {
      "Amount": 2430,
      "CurrencySymbol": "£",
      "FileUrl": "/services/statement/export/111"
    },
    {
      "Amount": 0,
      "CurrencySymbol": "£",
      "FileUrl": "/services/statement/export/109"
    },
    {
      "Amount": -196,
      "CurrencySymbol": "£",
      "FileUrl": "/services/statement/export/102"
    },
    {
      "Amount": -140,
      "CurrencySymbol": "£",
      "FileUrl": "/services/statement/export/106"
    }
  ],
  "AnnualStatements": [
    {
      "Amount": 2430,
      "CurrencySymbol": "£",
      "FileUrl": "/services/annualstatement/export?CompanyId=1710&From=2018-11-01&To=2018-12-31"
    }
  ]
}
```
