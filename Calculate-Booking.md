**Request Url: /apis/booking/calc**

_Request:_

```
Properties[0].Id=8849&Properties[0].Checkin=2015-11-15&Properties[0].Checkout=2015-11-25&Properties[0].Adults=1&Properties[0].Children=&Properties[0].Infants=

```

_Response:_

```json
{
  "BalanceDueDate": "2015-10-23T10:53:34.1774541Z",
  "BookingFee": 25,
  "Charges": 0,
  "PaymentDue": 25,
  "FullPaymentValue": 25,
  "DepositPaymentValue": 25,
  "PricingTotal": 25,
  "PaymentTotal": 25,
  "Currency": "",
  "VATRate": 20,
  "PropertyItems": [
    {
      "Id": 8849,
      "Title": null,
      "Discount": 0,
      "Extras": 0,
      "Insurance": 0,
      "AgentFee": 0,
      "BreakagesDeposit": 0,
      "BreakagesDepositInTotalPrice": false,
      "Commission": 0,
      "CommissionTax": 0,
      "ExtrasCommission": 0,
      "ExtrasCommissionTax": 0,
      "OwnerExtrasCommission": 0,
      "OwnerExtrasCommissionTax": 0,
      "OtherExtrasCommission": 0,
      "OtherExtrasCommissionTax": 0,
      "ExtrasToOwner": 0,
      "ExtrasToOther": 0,
      "OwnerAmount": 0,
      "OwnerTotal": 0,
      "Amount": 0,
      "Total": 0,
      "Message": "Booking overlaps with another booking."
    }
  ]
}
```