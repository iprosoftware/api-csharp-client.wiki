**Request Url: /apis/propertysearchlite?size=15&index=1&checkIn=2020-01-01&checkout=2020-01-08&Adults=1&Children=&Nights=&PriceFilterType=Nightly&NightlyPriceRange=10,600&WeeklyPriceRange=&IsBrokenRule=false**

This API is a lightweight version of the property search API.  It only returns the property Id and display price of matching properties, but it is designed to return the results very quickly.

* `PriceFilterType` can be "Nightly" or "Weekly". If it is Nightly, then `NightlyPriceRange` should be set. If it is Weekly, then `WeeklyPriceRange` should be set.

* `IsBrokenRule` Possible values: false, true, any.  False: return only those properties where the booking rules haven't been broken, True: Return only the properties where the booking rules have been broken, any: return all matching properties regardless of if the booking rules have been broken.  The default value is false.

_Response:_

```json
{
   "TotalHits":3,
   "Items":[
      {"Id":10606,"DisplayPrice":3200.00},
      {"Id":10203,"DisplayPrice":3195.00},
      {"Id":10556,"DisplayPrice":1795.00}
   ]
}
```