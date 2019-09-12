_Request:_

* Url `/apis/vouchers`

* Method `POST`

* Content-Type `application/json`

* Payload
1. `"TypeOfDiscount"` 0-FixedValue, 1-Percentage
2. `"ValidFor"` 0-BookedBetween, 1-HolidayDates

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