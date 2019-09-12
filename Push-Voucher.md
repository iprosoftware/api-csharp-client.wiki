_Request:_

* Url `/apis/vouchers`

* Method `POST`

* Content-Type `application/json`

* Payload
```json
{
  "VoucherCode": "HRLH001",
  "VoucherValue": 100,
  "TypeOfDiscount": 1,
  "ValidFor": 1,
  "MinimumNights": 7,
  "ValidFrom": "2019-09-12",
  "ValidTo": "2019-12-31",
  "PropertyIds": "8849,8850",
  "ContactId": "68",
  "Notes": "General discount to use on quotes",
}
```
* `"VoucherCode"` `required`
* `"VoucherValue"` `required`
* `"TypeOfDiscount"` `required` `0`-Fixed Value, `1`-Percentage
* `"ValidFor"` `0`-Booked Between (default), `1`-Holiday Dates
* `"MinimumNights"` Set x number of minimum night booking to be valid (1 - 30)

_Error Response:_

* Content-Type `application/json`

* Payload

```json
{
  "Success": true,
  "Message": "Voucher Updated Successfully",
  "CreatedNew": false
}
```