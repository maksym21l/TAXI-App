# User Stories & Acceptance Criteria

---

# Registration & Authentication

## US-01 Passenger Registration

### User Story
As a passenger,  
I want a simple registration process,  
so that I can start using the taxi service quickly.

### Acceptance Criteria
- Passenger can open registration form
- Passenger can enter name, phone number and password
- System validates entered data (phone number must be unique)
- Passenger account is created successfully
- Passenger receives confirmation message

---

## US-02 Driver Registration

### User Story
As a driver,  
I want a fast registration process,  
so that I can start working quickly.

### Acceptance Criteria
- Driver can complete registration form
- Driver can enter vehicle information
- System validates driver data
- Driver account is created successfully
- Driver account gets "pending review" status and cannot go online until administrator verification (BR-08)

---

## US-03 Login

### User Story
As a passenger,  
I want to log in using my phone number and password,  
so that I can request taxi rides.

### Acceptance Criteria
- User can enter phone number and password
- System validates credentials
- User is redirected after successful login
- Error message is shown for invalid credentials
- User session is created successfully

---

## US-04 Stay Logged In

### User Story
As a user,  
I want to stay logged in on my device,  
so that I do not need to enter credentials every time.

### Acceptance Criteria
- System remembers authorized user
- User stays logged in after app restart
- Session expires after logout
- Unauthorized users cannot access account
- User can manually log out

---

# Order Taxi

## US-05 Quick Driver Search

### User Story
As a passenger,  
I want quick driver search,  
so that I can reach my destination faster.

### Acceptance Criteria
- Passenger can enter pickup location
- System searches nearby drivers
- System automatically assigns the nearest available driver
- Driver receives ride request
- Passenger sees estimated arrival time

---

## US-06 Nearby Orders for Drivers

### User Story
As a driver,  
I want to receive nearby ride requests,  
so that I can get more orders efficiently.

### Acceptance Criteria
- Driver receives nearby ride requests
- Request is sent to the nearest available driver first
- Driver can accept or reject request
- If the driver rejects, the request goes to the next nearest driver
- Driver sees pickup point, distance, price and passenger rating

---

## US-07 Automatic Price Calculation

### User Story
As a passenger,  
I want the system to calculate ride price automatically,  
so that I can estimate trip cost before ordering.

### Acceptance Criteria
- System calculates ride price automatically
- Price depends on trip distance
- Price depends on the tariff of the selected vehicle category
- Passenger sees estimated total price
- Price updates after route changes

---

## US-08 Driver Rating Visibility

### User Story
As a passenger,  
I want to see driver ratings,  
so that I know who is coming and can cancel if I do not trust the driver.

### Acceptance Criteria
- Driver rating is shown with driver details after the driver accepts the order
- Rating is displayed correctly
- Rating contains average score
- Rating shows the average score and the number of completed rides
- Only completed rides affect rating

---

# Ride Cancellation

## US-09 Cancel Ride

### User Story
As a passenger,  
I want to cancel a ride quickly,  
so that I do not waste time if plans change.

### Acceptance Criteria
- Passenger can cancel ride before pickup
- System updates ride status
- Driver receives cancellation notification
- Passenger receives confirmation message
- If card payment — the blocked amount is released
- Cancelled ride is saved in history

---

# Driver Rating

## US-10 Rate Driver

### User Story
As a passenger,  
I want to rate the driver after the trip,  
so that other users can see service quality.

### Acceptance Criteria
- Passenger can rate driver after trip
- Rating scale is from 1 to 5
- Passenger can leave comment
- System saves rating
- Driver rating updates automatically

---

## US-11 Driver Receives Ratings

### User Story
As a driver,  
I want passengers to rate me after rides,  
so that I can maintain a good reputation.

### Acceptance Criteria
- Driver receives passenger ratings
- Ratings affect overall score
- Driver can see feedback history
- System calculates average rating
- Only completed trips can be rated