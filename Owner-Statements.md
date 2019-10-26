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
      "FileUrl": "/apis/statement/1710/pdf/111"
    },
    {
      "Amount": 0,
      "CurrencySymbol": "£",
      "FileUrl": "/apis/statement/1710/pdf/109"
    },
    {
      "Amount": -196,
      "CurrencySymbol": "£",
      "FileUrl": "/apis/statement/1710/pdf/102"
    },
    {
      "Amount": -140,
      "CurrencySymbol": "£",
      "FileUrl": "/apis/statement/1710/pdf/106"
    }
  ],
  "AnnualStatements": [
    "/apis/statement/1710/pdf/annual?from=2018-10-28&to=2019-10-27"
  ]
}
```
