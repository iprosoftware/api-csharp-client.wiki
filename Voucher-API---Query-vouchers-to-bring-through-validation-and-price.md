**Request Url: /apis/ /vouchers/[code]**

* [code] = The unique code of the voucher

_Response:_

`VoucherCode : "100 1086" <br />
VoucherValue | "100" <br />
CalculationTypeID" : "0" - 0 = Fixed value & 1 = Percentage <br />
ValidTypeID": "0" - 0 = Booked Between & 1 = Holiday Dates <br />
ValidFrom" : "2016-05-13" <br />
ValidTo" : "2016-05-20", <br />
MinimumNights" : "7", <br />
PropertyIds": "NULL", - List of propertyIDs where offer is applicable <br />
ContactID": "NULL", - Contact Email valid for voucher, convert ID to Primary Email <br />
DisableAddUp" : "0" - 0 discount can apply on top of another discount, 1 = discount cannot be used in conjuction with another discount <br />
ExpireOnBooked": "0" - 0 = Expired No, 1 = Expired Yes, cannot be used again <br />
DiscountTypeID": "0" - Discount Type 0 = Discount not deducted, 1 = Voucher discounted from commission, 2 = voucher deducted from owner amount, 3 = Discount split 50 / 50 between owner and agency, 4 = Discount / commission calculated on Net Price <br />
Notes": " ", <br />
CreationTime": "2016-04-04 11:15:10", <br />
LastUpdateTime": "2016-11-10 14:41:57"`