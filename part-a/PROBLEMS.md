# IRCTC Problem Discovery — Part A
 
## Summary
- Total problems documented: 6 (3 given + 3 self-discovered)
- Platform explored: irctc.co.in (live, as of today)
- Devices used: Desktop Chrome, Mobile Chrome
 
---
 
## Problem 1: Tatkal Booking Crashes at 10:00 AM [Given]
 
**What is broken:**
The IRCTC website's infrastructure fails to handle the massive surge in traffic when the Tatkal booking window opens. Users experience unresponsiveness, session timeouts, silent failures with no loading indicators, and payment gateway crashes. There is zero feedback provided on wait times or queue positions during the failure.
 
**Affected users:**
Tatkal passengers across India (hundreds of thousands of daily users) desperately trying to secure last-minute emergency travel tickets.
 
**Frequency:**
Daily, precisely between 10:00 AM and 10:15 AM (AC classes) and 11:00 AM to 11:15 AM (Non-AC classes).
 
**Current flow — step by step:**
1. User opens IRCTC at 9:50 AM and logs in.
2. User enters journey details (source, destination, date) and selects "Tatkal" quota.
3. User clicks "Search" at exactly 10:00 AM.
4. The page hangs with no loading indicator, or eventually shows the train list after a severe delay.
5. User clicks "Book Now" for the desired train.
6. The screen freezes, or the user is abruptly logged out with a "Session Expired" error.
7. User frantically logs back in, only to find the Tatkal quota is completely exhausted.
 
**Where exactly it breaks:**
Step 4 and Step 6. The system fails to gracefully manage the concurrent database read/write requests, leading to dropped connections. The lack of an explicit queuing system means users are kept in the dark and ultimately fail to book tickets despite being on time.
 
---
 
## Problem 2: Search Filters Do Not Work Reliably [Given]
 
**What is broken:**
The search filters (Class, Quota, Departure Time) on the train listing page exhibit buggy behavior. Applying filters sometimes doesn't update the results accurately, and navigating away and hitting "Back" causes filters to reset visually while remaining applied in the backend, or vice versa, creating a mismatch in the UI state.
 
**Affected users:**
Users looking for specific train options, particularly those planning complex itineraries or seeking specific travel classes among dozens of available trains.
 
**Frequency:**
High. This occurs on almost every search session where a user iteratively explores different filter combinations.
 
**Current flow — step by step:**
1. User searches for trains between two major cities (e.g., New Delhi to Mumbai).
2. The search results page loads displaying all available trains.
3. User applies a filter: "Sleeper Class (SL)" and "Available Seats Only".
4. The page reloads, but some trains with Waitlisted tickets still appear in the results.
5. User clicks on a train to view details, then clicks the browser "Back" button or the site's "Back" navigation.
6. The filter checkboxes appear unchecked (reset), but the results still show only the filtered subset.
7. User tries to apply a new filter, and the results become completely inconsistent or show "No trains found".
 
**Where exactly it breaks:**
Steps 4 and 6. The front-end state management is disjointed from the back-end API responses. The filters are not persisted correctly in the URL parameters or local storage, causing the state to break when navigating backward or applying multiple complex filter combinations.
 
---
 
## Problem 3: Seat Selection Resets [Given]
 
**What is broken:**
During the booking flow, user preferences for seat/berth selection (e.g., Lower Berth preference) often get silently reset or ignored when transitioning from the passenger details screen to the payment gateway. 
 
**Affected users:**
Elderly passengers, pregnant women, and families who rely heavily on specific seat assignments (like Lower Berths) for comfortable travel.
 
**Frequency:**
Moderate to High, especially noticeable on mobile web browsers where form state retention is flaky.
 
**Current flow — step by step:**
1. User searches for a train and selects "Book Now" for a chosen class.
2. User arrives at the Passenger Details page.
3. User enters passenger name, age, gender, and explicitly selects "Lower Berth" from the Preference dropdown.
4. User fills in CAPTCHA and clicks "Continue".
5. User reaches the Review Journey page and notices the "Lower Berth" preference is missing from the summary.
6. User clicks "Back" to correct it, but the entire passenger form has been cleared.
7. User re-enters all details, proceeds to payment, and later finds the booked ticket has assigned an Upper Berth despite the preference.
 
**Where exactly it breaks:**
Step 5. The selected berth preference fails to accurately pass through the payload between the Passenger Details component and the Review/Payment component. The silent failure means users only realize the preference was ignored after the non-refundable ticket is booked.
 
---
 
## Problem 4: CAPTCHA Loop on Login/Payment [Self-Discovered]
 
**What is broken:**
Users are repeatedly prompted to enter CAPTCHA despite entering the correct characters. The CAPTCHA image either fails to load completely, or the validation service rejects perfectly correct inputs, throwing the user into a frustrating infinite loop.
 
**Affected users:**
All users, particularly those on mobile browsers with slower networks or smaller screens where the distorted CAPTCHA text is harder to read.
 
**Frequency:**
High. Frequently occurs during peak hours or when the user's session has been idle for even a brief period.
 
**Current flow — step by step:**
1. User attempts to log in or reaches the final payment confirmation screen.
2. User is presented with a distorted text CAPTCHA.
3. User carefully types the exact characters shown in the image.
4. User clicks "Submit" or "Sign In".
5. The page reloads and displays an error: "Invalid CAPTCHA" without any further explanation.
6. A new CAPTCHA is generated. User types it correctly again.
7. The system rejects it again, looping indefinitely until the user abandons the process or the session expires.
 
**How I found it:**
While testing the login flow on a mobile browser simulator, I encountered this loop. I was trying to log in to my account to check PNR status.
 
**Where exactly it breaks:**
Step 5. The session token associated with the CAPTCHA image expires too quickly on the backend, or the asynchronous validation request is mismatched with the current CAPTCHA state, causing valid inputs to be rejected by the server.
 
**Screenshot or description:**
The user sees the login modal with a red error text "Invalid Captcha. Please enter the valid captcha." appearing above the newly re-rendered CAPTCHA image.
 
---
 
## Problem 5: Vikalp Scheme Confusion [Self-Discovered]
 
**What is broken:**
The "Vikalp" (Alternate Train Accommodation Scheme) opt-in process during booking lacks clarity. Users are presented with a checkbox with little explanation. If opted in, there's no clear UI indicating which alternate trains were actually selected, and post-booking, the PNR status page provides confusing or zero feedback regarding whether a Vikalp seat was assigned.
 
**Affected users:**
Waitlisted passengers who are desperate for a confirmed ticket but unaware of the rigid constraints of the Vikalp scheme.
 
**Frequency:**
Moderate. Happens on almost every waitlisted ticket booking.
 
**Current flow — step by step:**
1. User is booking a ticket that is currently in "Waitlist" status.
2. On the Passenger Details page, user sees a checkbox: "Opt for Vikalp Scheme".
3. User checks the box, hoping it increases chances of a confirmed ticket.
4. The system asks to select alternate trains from a cluttered, non-intuitive popup list.
5. User selects a few trains and proceeds to payment.
6. The ticket is booked as Waitlisted. User checks PNR status later.
7. The PNR status simply shows "Waitlisted" with no indication that Vikalp is active or which alternate trains are being monitored, leaving the user completely anxious.
 
**How I found it:**
I simulated booking a waitlisted ticket on a popular route. The Vikalp option popped up, but the interface to select alternate trains was a plain table with no clear way to understand timings, and the final ticket gave no reassurance.
 
**Where exactly it breaks:**
Step 7. The post-booking experience (PNR Status Page) completely fails to surface Vikalp state. The user has no mental model of what the system is doing in the background, creating anxiety and leading them to manually cancel and rebook.
 
**Screenshot or description:**
The PNR status page shows the standard "Current Status: W/L 12" without any banner or badge indicating "Vikalp Active: Monitoring 3 alternate trains".
 
---
 
## Problem 6: Unclear Convenience Fee & Cancellation Charges Breakdown [Self-Discovered]
 
**What is broken:**
During the ticket cancellation flow, the system fails to provide a transparent, upfront breakdown of the cancellation charges, IRCTC convenience fees, and the exact final refund amount *before* the user hits the irreversible "Confirm Cancellation" button.
 
**Affected users:**
Users who need to cancel tickets and need to know exactly how much money they will lose to make an informed decision (e.g., comparing cancellation cost vs. changing passenger name).
 
**Frequency:**
High. Every time a user initiates a ticket cancellation.
 
**Current flow — step by step:**
1. User navigates to the "Booked Ticket History" section.
2. User selects a ticket and clicks "Cancel Ticket".
3. The system shows the passenger names and checkboxes to select who to cancel.
4. User selects the passenger and clicks "Cancel".
5. A basic confirmation popup appears asking "Do you want to process the cancellation?" but it shows NO financial figures.
6. User clicks "Yes", blindly accepting the terms.
7. Only *after* the ticket is cancelled permanently does the system display the exact refund amount and deductions.
 
**How I found it:**
I went to the cancellation flow of a previously booked ticket. I wanted to see how much refund I would get before committing, but the UI offered no preview of the charges.
 
**Where exactly it breaks:**
Step 5. The cancellation confirmation modal is missing critical dynamic data (the financial calculation). It asks the user to make a blind financial decision, violating basic e-commerce transparency principles.
 
**Screenshot or description:**
The screen shows a generic browser alert or a simple modal "Are you sure you want to cancel?" with no mention of "Cancellation charge: ₹120. Final refund: ₹850".
