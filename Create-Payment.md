**Request Url: /apis/payments**

_Request Body:_

```
Amount=200&BookingId=4354&Charges=10&Currency=€&Comments=Test from iPro&PaymentMethod=PayPal&PaymentScheduleIds=1,2&PaymentDate=2015-08-22&Status=1&PropertyId=,BalanceDueDate==2015-09-22
```

* ``Amount `` : (Compulsory) You must push the iPro PropertyID when creating a new booking

* ``BookingID `` : (Compulsory) You must push the iPro PropertyID when creating a new booking

* ``PaymentSchedules `` : (Compulsory) This should always be set to 1,2

* ``Status `` : (Compulsory) 0, 1, 2

0 = Cleared Payment Status

1 = Not Cleared Payment Status

2 = Deferred Payment Status - The money will be paid at a later date but has been accepted

* ``Currency `` : (Compulsory) You must push correct currency for the booking, iPro does not allow multi currency payments for one booking

* ``PaymentDate `` : (Compulsory) You must set the date in format yyyy-mm-dd

* ``PaymentMethod`` : (Compulsory) You must use an exact word match with payment methods setup in iPro

* ``Comments `` : (Optional) We recommend recording the source of the payment i.e Guest Portal, Checkout Page, Payment page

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

**Payment Schedules:**

For advanced setup's it is possible to assign payments to individual payment schedules by setting the scheduleID.  However we recommend allowing iPro to allocate the money automatically by always pushing 1,2