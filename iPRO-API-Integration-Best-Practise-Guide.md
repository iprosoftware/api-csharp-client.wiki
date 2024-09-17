# **iPRO API Integration Guide**


## **Overview**
This guide walks you through a sequence of API endpoints that enable a smooth integration of iPRO's booking and property management functionalities into your web platform. By setting up these endpoints, you can retrieve property data, check availability, calculate booking costs, and handle lead creation and booking processes. It also covers managing property updates and availability checks through automated CRON jobs.


## **1. Get Property List**
**Request URL:** `/apis/properties`

This endpoint retrieves the list of all properties available in the iPRO system. The response will contain a list of property IDs and their associated details, which you can use for further API calls.

**Response Example**

```
[
    {"PropertyId":7858,"Details":{"Rates":"No","PropertyDetails":"Yes"}},
    {"PropertyId":7864,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}},
    {"PropertyId":7902,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}}
]
```

## **2. Pull Property Information**
**Request URL:** `/apis/properties/{propertyId}`

Use this endpoint to pull detailed information for a specific property. You’ll need to pass the property ID in the URL.

* **Request Parameter:** `{propertyId}` (Compulsory)
  *  The unique property ID.

**## 3. Day Availability API (Live Availability)**
**Request URL: **`/apis/property/dayavailability?propertyId={propertyId}&start={startDate}&end={endDate}`

This endpoint checks the availability of a property for specific days.

* **Request Parameter:**
  * `propertyId:` ID of the property to check.
  * `startDate:` Starting date for availability (in `YYYY-MM-DD` format).
  * `endDate:` Ending date for availability.

The response will provide live availability data for the property between the start and end dates specified.

## **4. Calculate Booking (Get Prices)**

**Request URL:** `/apis/property/calculatebooking?propertyId={propertyId}&start={startDate}&end={endDate}&adults={adults}&children={children}&infants={infants}`

This endpoint calculates the booking price based on the selected dates and number of guests.

* **Request Parameter:**
  * `propertyId`: ID of the property.
  * `startDate`: Check-in date.
  * `endDate`: Check-out date.
  * `adults`: Number of adults.
  * `children`: Number of children (Optional).
  * `infants`: Number of infants (Optional).

This will return the total price and any other financial details required to finalise the booking.

## **5. Create Lead**

**Request URL:** `/apis/leads/create`

This endpoint allows you to create a lead. The lead information can later be used to create a booking.

* **Request Parameters:**
  * Include contact details such as `FirstName`, `LastName`, `Email`, `Telephone`, `Mobile`, and `City`.

This will return a lead ID, which is essential when creating a booking.

## **6. Create Booking**
**Request URL:** `/apis/booking`

This endpoint pushes a new booking to iPRO. You can create various booking types such as provisional bookings, owner bookings, or standard bookings with or without payments.

* **Key Query Parameters:**
  * `PaidAmount`: Specify the payment amount or set `PaidAmount=0` for provisional bookings.
  * `Contact`: Include contact details such as `FirstName`, `LastName`, `Email`, and `Mobile`.
  * `Properties[0].Id`: Property ID.
  * `Properties[0].Checkin`: Check-in date.
  * `Properties[0].Checkout`: Check-out date.
  * `Properties[0].LeadGuestName`: Lead guest’s name.
  * `Properties[0].Adults`: Number of adults.
  * `PaymentMethod`: Payment method used (e.g., `Debit Card`).

This call will return a `BookingId` and a `PaymentUrl` if payments are involved.

## **7. Check Properties Last Updated**

To ensure your property details are up-to-date, you need to monitor for updates in property information or rates. This is done by setting up a **CRON job** that checks for updates.

**Request URL:** `/apis/properties/lastupdated?lastUpdated={time}`

* **Request Parameter:**
  * `lastUpdated`: Time in minutes to check for property updates.

This will return a list of properties with updated details or rates within the specified timeframe.

**Response Example:**

```
[
    {"PropertyId":7858,"Details":{"Rates":"No","PropertyDetails":"Yes"}},
    {"PropertyId":7864,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}},
    {"PropertyId":7902,"Details":{"Rates":"Yes","PropertyDetails":"Yes"}}
]
```

If the `Rates` or `PropertyDetails` are marked as updated, you will need to call the respective detail or rate endpoints to get the latest information.

## **8. Properties Availability Check**

In addition to checking property updates, it’s important to monitor property availability, especially when new bookings or blockouts occur. Use this endpoint to track properties with updated availability:

**Request URL:** `/apis/property/dayavailabilitycheck?lastUpdated={time}`

* **Request Parameter:**
  * `lastUpdated`: Time in minutes to check for changes in availability.

**Response Example:**

```
[
    {"PropertyIDs":[7858,7864,7902]}
]
```

This will return a list of property IDs that have had availability changes, such as bookings or blockouts.

## **9. CRON Job Setup for Property Updates and Availability**

To keep your website or application synchronized with iPRO, set up a CRON job that runs every minute to check for property updates and availability changes.

1. **Check for property details or rates updates:**
   Call `/apis/properties/lastupdated?lastUpdated=1` every minute.

2. **Check for availability changes:**
   Call `/apis/property/dayavailabilitycheck?lastUpdated=1` every minute.

3. **Log the Success of Each CRON Job:**
   Track the time of the last successful CRON job. If your job fails and misses updates, adjust the `lastUpdated` parameter accordingly 
   (e.g., if the last successful check was 30 minutes ago, use `lastUpdated=30`).

## **Conclusion**

By following these steps, you can integrate iPRO's APIs into your platform, allowing you to manage property data, check availability in real-time, calculate booking costs, and process bookings efficiently. Setting up a reliable CRON job will ensure that your property information remains accurate and up-to-date with any changes in the iPRO system.

