_Request:_

* Url `/apis/statement/{ownerid}/statements?index=1&size=15`

* Parameter `ownerid` is the property owner id, it is integer

* Method `GET`

_Response:_

```json
{
  "OwnerId": 6632,
  "TotalCount": 2,
  "TotalPages": 1,
  "Items": [
    {
      "Category": "Annual Statement",
      "FileUrl": "https://secure.perfectstays.co.uk/letters/statements/6632/8758/19539.pdf"
    },
    {
      "Category": "Annual Statement",
      "FileUrl": "https://secure.perfectstays.co.uk/letters/statements/6632/11920/23466.pdf"
    }
  ]
}
```
