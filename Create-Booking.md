**Request Url: /apis/booking**

By using different parameters within the API you can push different booking types through to iPro

* Provisional Booking
* Deposit Paid
* Balance Paid
* Owner Booking (Blockout, Maintenance, Own Use, Owner Family, etc..)

_Request Body:_

```
BookingTagIds=&EnquiryId=&Source=&PaidAmount=300.00&Contact.ContactId=&Contact.Title=Mr&Contact.FirstName=Ronglin&Contact.LastName=Chen&SendEmail=true&Contact.Email=rulee@ipro-software.com&Contact.Email1=&Contact.Telephone=0592539975&Contact.Mobile=15078248863&Contact.Address1=&Contact.Address2=&Contact.City=xiamen&Contact.County=&Contact.Postcode=361000&Contact.Country=&Contact.Source=&Properties[0].Id=8849&Properties[0].Checkin=2017-11-23&Properties[0].Checkout=2017-11-30&Properties[0].LeadGuestName=Rulee Chen&Properties[0].InsuranceBreakages=1&Properties[0].CommissionType=0&Properties[0].LeadGuestAge=&Properties[0].LeadGuestPassport=&Properties[0].Adults=1&Properties[0].Children=&Properties[0].Infants=&Properties[0].Guests[0].Name=Bruce Lee&Properties[0].Guests[0].Age=&Properties[0].Guests[0].Passport=&Properties[0].Guests[1].Name=Wen Ye&Properties[0].Guests[1].Age=&Properties[0].Guests[1].Passport=&Properties[0].Extras[0].Id=8297&Properties[0].Extras[0].Qty=1&Properties[0].Extras[1].Id=9240&Properties[0].Extras[1].Qty=1&PaymentMethod=Debit%20Card&PaymentToken=d7124bc2-7276-473e-9c37-a1b154b8404e&CardPartialNumbers=1234&IsDeferredPayment=&SagepaySecurityKey=&SagepayVendorTxCode=&SagepayVPSTxId=&SagepayTxAuthNo=&CardType=VISA&InternalNotes=notes&BrandId=1
```

* ``PaymentToken`` When you use payment provider which supports token payment (such as SegePay and CardSave), you can pass the payment token to us, so that the user can charge the cost from the card in our site via payment token system.

* ``CardPartialNumbers`` You should provide the last 4 digits of the credit card number when you pass the payment token.

* ``IsDeferredPayment`` When the booking payment is deferred payment, please indicate IsDeferredPayment=true and the related deferred payment tokens.

* ``CardType`` should be any value of "VISA", "MASTERCARD", "MAESTRO", "AMEX".

* ``InsuranceBreakages``: None = 0, Insurance = 1, BreakagesDeposit =2

* ``SendEmail``: true/false allows you to set whether to send or NOT send the emails

* ``CommissionType``: Discount not deducted = 1, Discount deducted from commission = 2, Discount deducted from owner amount = 3, Discount split between owner and commission 50/50 = 4, Commission Based on Net Price = 5

* ``internalNotes `` : This parameter will allow you to push any notes from your custom checkout process into "Private Internal Notes" within the booking page

* ``voucherCode `` : This parameter will allow you to push the voucherCode with the booking, iPro will validate the voucherCode and confirm if accepted i.e. &voucherCode=AB1234

* ``GuestNotes `` : This parameter will allow you to push guest notes into "Guest Notes" field within the booking page

* ``AccommodationCost `` : This parameter will allow you to specify the cost of the booking.  If not included the cost will be calculated based on the rates, but if it is included the price in the booking will be set to this value

* ``ownerAmount `` : This parameter will allow you to specify the amount that the owner receives from the booking.  If not included the owner amount  will be calculated based on the commission, but if it is included the owner amount in the booking will be set to this value

* ``BookingTagIds `` : These are defined within settings > Booking Tags, they allow you to tag a booking with the relevant tag i.e. 'Website Booking', 'Website Booking in Progress'.  Please note that iPro has automated tags  based on criteria so you do not need to manage everything via the create booking API

* ``EnquiryID `` : When a client is visits the website from an enquiry link, we will pass the enquiryID into the URL. This means you can 'Create the Booking' with reference to the original enquiry source so that we can link the 2 records together automatically.

* ``PaidAmount `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

**Sending the contact information within the 'Create Booking' API Call**

![](https://www.iprodemo.co.uk/media/2699804/Screenshot-2020-11-11-at-124807.png)

* ``Contact.ContactId `` : If the guest has signed in or you are processing an 'Owner Booking' you can push the contactID and we will automatically assign the booking to that contact.

* ``Contact.Title `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.FirstName `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.LastName `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Email `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Email1 `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Telephone `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Mobile `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Address1 `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Address2 `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.City `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.County `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Postcode `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

* ``Contact.Country `` : If you are creating a booking with a confirmed payment, you will need to push the paidAmount with the 'Create Booking' API call.  If you wish to push a provisional booking then set this amount to 0 as follows PaidAmount=0

_Response:_

```json
{
  "Success": true,
  "BookingId": 3347,
  "PaymentUrl":"http://booking.clientdomain.com/tenerife/golf-del-sur/villa-mountain-view?alttemplate=make-booking-payment&id=3683"
}
```

The paymentURL allows you to use the built in payment providers within your custom checkout process, you will need to provide iPro with a returnURL so that we can direct the customer back to your website on completion.