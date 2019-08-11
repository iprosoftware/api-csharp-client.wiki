**Request Url: /apis/payments**

_Request Body:_

```
Amount=200&BookingId=4354&Charges=10&Currency=€&Comments=Test from iPro&PaymentMethod=PayPal&PaymentScheduleIds=1,2&PaymentDate=2015-08-22&Status=1&PropertyId=,BalanceDueDate==2015-09-22
```

_Response:_

```json
{
  "Success": true,
  "PaymentId": 1207
}
```

**Payment Status:**

0 = Cleared

1 = Not Cleared

2 = Deferred

Payment Schedules:

YOU MUST DEFINE THE PAYMENT SCHEDULE

1 = Pay Booking Fee, Deposit, Balance, Extras in Order

Assign specific payment schedule ID = 54828

The *PaymentScheduleIds* determine to which payment schedule the payment you are sending will be applied (e.g. rental deposit, rental balance).

Setting the value as "1,2" will automatically link the payment towards the rental deposit, and if that's already paid will automatically link it then to the rental balance.