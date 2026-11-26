# Business Rules — Taxi App

---

### BR-01 — Price is calculated before order confirmation

The system calculates the ride cost automatically based on route distance and the tariff of the selected vehicle category. The passenger sees the estimated price before confirming the order. Confirmation is not possible without displaying the price.

---

### BR-02 — Tariff depends on vehicle category

The system has multiple vehicle categories (e.g. Economy, Comfort, Business). Each category has its own tariff set by the administrator. The passenger selects a category before ordering and sees the corresponding price.

---

### BR-03 — Card payment: amount is blocked at confirmation and charged after the ride

If the passenger selected card payment, the estimated ride price is blocked on the card (pre-authorization) when the passenger confirms the order. The blocked amount is charged after the driver marks the ride as completed. If no driver is found or the ride is cancelled before pickup, the hold is released and no money is charged. If the passenger changes the route during the ride, the price is recalculated and the passenger is notified before the final charge.

---

### BR-04 — Cash payment is recorded after ride completion

If the passenger selected cash, the system records the transaction as "paid in cash" only after the driver marks the ride as completed. Until then, the transaction has the status "pending payment".

---

### BR-05 — Driver cannot start a new ride while current ride is active

A driver can have only one active order at a time. The system does not send new ride requests to a driver until their current ride is completed or cancelled.

---

### BR-06 — Ride request is sent only to active drivers within search radius

The system sends a ride request only to drivers who: have "online" status enabled, are within the search radius from the pickup point, and have no active order. Drivers outside the radius or with "offline" status do not receive the request.

---

### BR-07 — Rating is available only after ride completion

The passenger can rate the driver, and the driver can rate the passenger, only after the ride has received "completed" status. Rating an incomplete or cancelled ride is not possible.

---

### BR-08 — Driver cannot start working without verification

A driver who has not been verified by the administrator cannot switch to "online" status or receive orders. The system blocks access to driver functions until the account is confirmed.

---

### BR-09 — Passenger cancellation after driver acceptance is recorded in the system

If the passenger cancels the ride after the driver has already accepted the order, the system records the cancellation and notifies the driver. The number of cancellations is stored in the passenger profile and is visible to the administrator. Frequent cancellations (for example, 5 or more within 7 days) can be a reason for temporary blocking by the administrator (FR-27). Cancellations do not change the numeric rating (BR-10).

---

### BR-10 — Administrator cannot manually change ratings

Driver and passenger ratings are formed exclusively based on ratings left after completed rides. The administrator has no right to manually edit the numeric rating value. This protects the system from abuse.
