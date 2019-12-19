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
  "TypeOfDeduction": 1,
  "ValidFor": 1,
  "MinimumNights": 7,
  "ValidFrom": "2019-09-12",
  "ValidTo": "2019-12-31",
  "PropertyIds": [8849, 8850],
  "ContactId": 68,
  "DisableAddUp": false,
  "ExpireOnBooked": true,
  "Status": 1,
  "Notes": "General discount to use on quotes",
}
```
* `"VoucherCode"` `required`
* `"VoucherValue"` `required`
* `"TypeOfDiscount"` `required` `0`-Fixed Value, `1`-Percentage
* `"TypeOfDeduction"` `required` `0`-Discount not deducted, `1`-Discount deducted from commission, `2`-Discount deducted from the owner amount, `3`-Discount split between owner and commission 50/50, `4`-Commission Based on Net Price, `5`-Voucher Added As Payment
* `"ValidFor"` `0`-Booked Between (default), `1`-Holiday Dates
* `"MinimumNights"` Set x number of minimum night booking to be valid (1 - 30)
* `"Status"` `0`-Empty (default), `1`-AgencyPaid, `2`-GuestPaid

_Response:_

* Content-Type `application/json`

* Payload

```json
{
  "Success": true,
  "Message": "Voucher Updated Successfully",
  "CreatedNew": false
}
```