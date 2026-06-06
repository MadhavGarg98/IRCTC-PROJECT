# IRCTC Feature Specifications — Part B

This document contains feature specifications, wireframes, and technical implementation plans to address the 6 critical pain points identified in [PROBLEMS.md](file:///c:/Users/Madhav%20Garg/OneDrive/Documents/Projects/irctc%20kalvium/part-a/PROBLEMS.md) from Part A.

---

## Table of Contents
1. [Feature 1: Tatkal Booking Virtual Queue](#feature-1-tatkal-booking-virtual-queue)
2. [Feature 2: Persistent Client-State URL Search Filters](#feature-2-persistent-client-state-url-search-filters)
3. [Feature 3: Persistent Passenger Form & Preference Validation](#feature-3-persistent-passenger-form--preference-validation)
4. [Feature 4: Dynamic Slider CAPTCHA & Expiring Session Validation](#feature-4-dynamic-slider-captcha--expiring-session-validation)
5. [Feature 5: Visual Vikalp Recommender & PNR Status Integration](#feature-5-visual-vikalp-recommender--pnr-status-integration)
6. [Feature 6: Upfront cancellation refund breakdown details modal](#feature-6-upfront-cancellation-refund-breakdown-details-modal)
7. [Peer Review Feedback & Technical Hardening](#peer-review-feedback--technical-hardening)

---

## Feature 1: Tatkal Booking Virtual Queue

### 1. Problem Statement (Traceability: P1)
During peak Tatkal booking windows (10:00 AM for AC and 11:00 AM for non-AC), the IRCTC website crashes under massive concurrent traffic. High database lock contention and session exhaustion lead to page freezes, silent failures, and sudden logouts, leaving users unable to secure tickets.

### 2. Proposed Solution (User Perspective)
To prevent server crashes, users will enter a virtual queue during Tatkal peak windows. When they click "Book Now", they receive a live queue ticket showing their exact position, an estimated waiting time, and a progress bar. Key booking information (passengers and train details) is locked in. When their position is reached, they get a 90-second checkout slot to proceed directly to the payment page. If their network drops, they have a grace period to rejoin without losing their place.

### 3. Before vs. After Wireframes

```
BEFORE: User clicks "Book Now" 
┌────────────────────────────────────────┐
│ [Spins Indefinitely] ... Loading       │
│                                        │
│          ⚠️ ERROR 504: GATEWAY TIMEOUT  │
│                                        │
│ [Go back to login screen]              │
└────────────────────────────────────────┘

AFTER: Redesigned Virtual Queue Interface (Mobile View - 375px)
┌────────────────────────────────────────┐
│ [Logo] IRCTC Tatkal Queue              │
├────────────────────────────────────────┤
│ 🚂 Train: 12622 Tamil Nadu Express     │
│ 🎫 Class: Sleeper | Quota: Tatkal      │
│ 👥 Passengers: 2 (Pre-filled & Saved)  │
├────────────────────────────────────────┤
│  STATUS: WAITING IN QUEUE              │
│                                        │
│       YOUR QUEUE POSITION: #4,281      │
│       ESTIMATED WAIT TIME: ~4 MINS     │
│                                        │
│  [=========>...................] 35%   │
│                                        │
│  Please do not refresh this page.      │
│  You will be automatically redirected   │
│  to payment when it's your turn.       │
├────────────────────────────────────────┤
│ 💡 Network Reconnect Grace: 45s active  │
└────────────────────────────────────────┘
```
**Interaction Annotations:**
* **Saved Details Summary:** Displayed at the top to reassure the user their booking options are locked.
* **Estimated Wait Time:** Dynamically calculated based on the checkout rate of the active database transactions.
* **Network Reconnect Grace:** Status indicator informing users that brief disconnects will not eject them from the queue.

### 4. Technical Implementation Plan
* **Affected Components:** Frontend (Web/Mobile), API Gateway (Rate Limiter), Redis Cluster (Sorted Sets), Queue Worker Service, Database (PostgreSQL reservation database).
* **New Data Requirements:**
  - Redis Sorted Set (`tatkal:queue:train_id:date`): Key is `session_id`, Score is entry timestamp.
  - Redis String (`tatkal:active:session_id`): Value is JSON metadata (pax, train details), TTL = 90s (when user is active in checkout).
* **API Changes:**
  - `POST /api/v1/booking/queue/join`
    - *What it does:* Enters the user into the virtual queue.
    - *Request:* `{ "train_no": "12622", "date": "2026-06-07", "class": "SL", "passengers": [{"name": "Ramesh", "age": 45}] }`
    - *Response:* `{ "queue_token": "qtoken_abc123", "initial_position": 4281, "est_wait_seconds": 240 }`
  - `GET /api/v1/booking/queue/status`
    - *What it does:* Long-polls (or WebSockets) to get live queue updates.
    - *Request:* Headers: `Authorization: Bearer qtoken_abc123`
    - *Response:* `{ "status": "waiting"|"active", "current_position": 182, "est_wait_seconds": 15, "redirect_token": "pay_xyz456" }`
* **Frontend State:** `queueStatus` (waiting/active/expired), `currentPosition` (int), `estWaitSeconds` (int), `reconnectGraceTimer` (int).
* **Third-Party Services:** AWS ElastiCache for Redis (scaling up during Tatkal hours).

### 5. Success Metrics
* Peak window API Gateway error rate drops from 12% to under 0.1%.
* Successful booking completion rate during the first 15 minutes of Tatkal increases from 40% to 75%.
* User drop-off during checkout page load decreases by 60%.

### 6. Edge Cases & Constraints
* **Session Timeout:** If the user stays in the queue for more than 15 minutes, a background ping keeps the user's IRCTC authentication session alive.
* **2G Network Dropouts:** If network goes offline, the frontend stores the queue token in `localStorage`. Upon reconnect within 45 seconds, the user is restored to their exact position.

---

## Feature 2: Persistent Client-State URL Search Filters

### 1. Problem Statement (Traceability: P2)
Train listing search filters (e.g. Class, Quota, Departure Time) are buggy and state-mismatched. Applying filters does not update lists reliably, and clicking the browser "Back" button resets checkboxes visually while keeping the filter applied in the backend (or vice-versa), confusing the user.

### 2. Proposed Solution (User Perspective)
Every time a user checks a filter checkbox (like "AC 3 Tier" or "Morning Departure"), the URL query parameters update instantly in the address bar. If they bookmark the page, refresh it, or navigate forward and back using the browser buttons, the filters and search results reflect the exact state represented in the URL.

### 3. Before vs. After Wireframes

```
BEFORE: Visually reset filters, mismatched results
┌────────────────────────────────────────┐
│ URL: /search-results                   │
├────────────────────────────────────────┤
│ FILTERS            │ RESULTS (Filtered)│
│ [ ] AC 3 Tier      │ Train 12622 (3A)  │
│ [ ] AC 2 Tier      │                   │
└────────────────────┴───────────────────┘

AFTER: Synchronized URL State & UI (Desktop View - 1200px)
┌────────────────────────────────────────────────────────────────────────┐
│ URL: /search?from=NDLS&to=MAS&class=3A,2A&departure=12-18              │
├────────────────────────────────────────────────────────────────────────┤
│ [Logo] IRCTC                                          [Profile Icon]   │
├────────────────────────────────────────────────────────────────────────┤
│  FILTERS APPLIED: [x] AC 3 Tier   [x] AC 2 Tier   [x] 12:00 - 18:00    │
├────────────────────┬───────────────────────────────────────────────────┤
│ Class              │ SEARCH RESULTS (Showing 2 matching trains)        │
│ [x] AC 3 Tier (3A) │                                                   │
│ [x] AC 2 Tier (2A) │ 🚂 12622 Tamil Nadu Express                       │
│ [ ] Sleeper (SL)   │    Departure: 15:00 | 3A: AVAILABLE   2A: WL 3    │
│                    │                                                   │
│ Departure Time     │ 🚂 12616 Grand Trunk Express                      │
│ [ ] 06:00 - 12:00  │    Departure: 17:40 | 3A: AVAILABLE   2A: WL 1    │
│ [x] 12:00 - 18:00  │                                                   │
└────────────────────┴───────────────────────────────────────────────────┘
```
**Interaction Annotations:**
* **URL Sync:** The query string directly maps checkboxes to active arrays.
* **Applied Filter Chips:** Shown at the top for quick removal of filters.
* **History State:** Moving forward/backward triggers Router location changes, updating state components cleanly.

### 4. Technical Implementation Plan
* **Affected Components:** Frontend Search Results Page, React/Angular Router component.
* **New Data Requirements:** None. No DB schema modifications needed.
* **API Changes:** No new API endpoints. Existing search API `/api/v1/trains` continues to process the filters passed directly from the parsed URL parameters.
* **Frontend State:**
  - Create a custom hook `useSyncedQueryState(key, defaultValue)`.
  - Listen to History API popstate events to trigger UI re-renders on back/forward browser navigation.
* **Third-Party Services:** None. Uses browser native History API.

### 5. Success Metrics
* Filter UI state mismatch issues drop to 0%.
* Conversion rate on search listing results increases by 10% due to smoother itinerary exploration.

### 6. Edge Cases & Constraints
* **Malformed URL Query Parameters:** If a user manually edits the query parameters to invalid values (e.g. `class=INVALID`), the frontend handles parsing gracefully by ignoring the invalid values and falling back to default filters rather than crashing the page.

---

## Feature 3: Persistent Passenger Form & Preference Validation

### 1. Problem Statement (Traceability: P3)
During booking, passenger berth preferences (like Lower Berth) are silently dropped when transitioning from passenger details to payment. Furthermore, hitting "Back" clears the passenger details form entirely, forcing users to re-type passenger names and ages.

### 2. Proposed Solution (User Perspective)
The page will save draft passenger details in the background. If a user clicks the "Back" button to correct an entry or if there is a validation failure, all passenger text fields, age selectors, and berth preferences remain populated. Additionally, when clicking "Proceed to Payment", a clear validation confirmation screen shows exactly which berth preferences are requested.

### 3. Before vs. After Wireframes

```
BEFORE: Blank passenger fields on back navigation
┌────────────────────────────────────────┐
│ [Back] PASSENGER DETAILS               │
├────────────────────────────────────────┤
│ Passenger 1: [                 ] Age:[]│
│ Berth Pref:  [No Preference        [v]]│
└────────────────────────────────────────┘

AFTER: Auto-Restored Passenger Draft with Validated Preferences (Mobile)
┌────────────────────────────────────────┐
│ [Back] Passenger Details   [Draft Saved]│
├────────────────────────────────────────┤
│ 👥 PASSENGER 1                         │
│ Name: [ Ramesh Kumar                 ] │
│ Age:  [ 68  ] | Gender: [ Male   [v] ] │
│ Berth Preference: [ Lower Berth   [v] ] │
│                                        │
│ 👥 PASSENGER 2                         │
│ Name: [ Sita Kumar                   ] │
│ Age:  [ 62  ] | Gender: [ Female [v] ] │
│ Berth Preference: [ Lower Berth   [v] ] │
├────────────────────────────────────────┤
│ ⚠️ Lower Berth allocation is priority-   │
│   requested for senior citizens.       │
├────────────────────────────────────────┤
│ [ Continue to Payment Review ]         │
└────────────────────────────────────────┘
```
**Interaction Annotations:**
* **Draft Saved Label:** Confirms to the user that form inputs are being auto-saved.
* **Lower Berth Priority Note:** Dynamically shows validation information when age is greater than 60 and lower berth is selected.

### 4. Technical Implementation Plan
* **Affected Components:** Passenger Details Form Component, Local Storage Manager, Booking Backend API, Database.
* **New Data Requirements:**
  - Table `passenger_preferences` in Database: Add column `requested_berth` (VARCHAR), `allocation_status` (PENDING, SUCCESS, FAILED).
* **API Changes:**
  - `POST /api/v1/booking/validate-details`
    - *What it does:* Validates the structure and preferences of the passenger payload.
    - *Request:* `{ "pnr_draft": "12345678", "passengers": [{"name": "Ramesh Kumar", "age": 68, "gender": "M", "berth_pref": "LOWER"}] }`
    - *Response:* `{ "status": "valid", "preference_notes": "Priority lower berth request registered for senior citizen." }`
* **Frontend State:** `passengerDrafts` array synced in real-time with browser IndexedDB.
* **Third-Party Services:** None. Uses browser native IndexedDB for storage.

### 5. Success Metrics
* 35% reduction in booking page drop-offs during passenger details entry.
* Elderly passenger ticket completion rate increases by 20%.

### 6. Edge Cases & Constraints
* **Device Storage Full:** If IndexedDB or local storage fails due to quota limits, the frontend falls back to standard in-memory React context, showing a non-blocking console warning.
* **Shared/Public Terminals:** To prevent privacy leaks on public computers, all locally cached drafts are completely purged once a ticket is booked successfully or the browser session is closed.

---

## Feature 4: Dynamic Slider CAPTCHA & Expiring Session Validation

### 1. Problem Statement (Traceability: P4)
Users are trapped in a CAPTCHA loop during peak booking or login flows. Despite entering the correct letters, the system rejects inputs because the CAPTCHA session token expires too quickly on the server or gets out of sync during peak database loads.

### 2. Proposed Solution (User Perspective)
Replace the legacy text CAPTCHA with a modern slide-to-verify slider. Instead of trying to read distorted letters, the user simply drags a puzzle piece into place. The interface shows a clear expiration countdown, letting the user know if they need to refresh. If the timer is about to run out, the CAPTCHA refreshes in place without resetting the login form.

### 3. Before vs. After Wireframes

```
BEFORE: Distorted text CAPTCHA, invalid error
┌────────────────────────────────────────┐
│ [ B T 8 9 X ]  [Reload Icon]           │
│ Enter CAPTCHA: [ bt89x               ] │
│ ❌ Invalid CAPTCHA. Please retry.      │
└────────────────────────────────────────┘

AFTER: Slider CAPTCHA with Active Expiration Timer (Mobile View)
┌────────────────────────────────────────┐
│ ENTER CAPTCHA TO SECURE BOOKING        │
├────────────────────────────────────────┤
│  ┌───────────────────────────────┐     │
│  │  [Puzzle Image Background]    │     │
│  │       [Empty Target Slot]     │     │
│  │   [Drag Piece]                │     │
│  └───────────────────────────────┘     │
│  [=========>                     ]     │
│    << Slide to fit puzzle piece >>     │
├────────────────────────────────────────┤
│  🕒 Captcha expires in: 01:42s         │
│  [Refresh Puzzle]   [Audio Mode]       │
└────────────────────────────────────────┘
```
**Interaction Annotations:**
* **Slider Component:** Drag-to-slide mechanism. Real-time feedback turns green on success.
* **Audio Mode:** Alternate access for visually impaired users.
* **Expiration Timer:** Displays exact TTL of the CAPTCHA backend session token.

### 4. Technical Implementation Plan
* **Affected Components:** Login Component, Payment Checkout Form, Captcha API Service, Redis session store.
* **New Data Requirements:**
  - Redis String (`captcha:session_id`): Value is the correct X-coordinate offset (float), TTL = 180s.
* **API Changes:**
  - `GET /api/v1/auth/captcha/puzzle`
    - *What it does:* Requests a new slide puzzle.
    - *Response:* `{ "captcha_id": "cap_9988", "background_base64": "data:image/png;base64...", "piece_base64": "data:image/png;base64...", "y_coordinate": 45, "expires_in": 180 }`
  - `POST /api/v1/auth/captcha/verify`
    - *Request:* `{ "captcha_id": "cap_9988", "x_offset": 142.5 }`
    - *Response:* `{ "status": "success", "verification_token": "token_jwt_9911" }`
* **Frontend State:** `dragXOffset` (float), `isVerified` (boolean), `captchaTimeRemaining` (int).
* **Third-Party Services:** None. Custom canvas puzzle rendering on backend to avoid external tracking API dependencies.

### 5. Success Metrics
* Captcha validation failure rate decreases from 30% to under 2%.
* Payment page abandonment rate due to Captcha loops drops by 50%.

### 6. Edge Cases & Constraints
* **Bot Injection:** To prevent automated solvers, puzzle piece shapes are randomized on the backend, and background images are noise-injected dynamically.
* **Slow Network (2G/3G):** Puzzle assets are compressed to under 15KB to prevent loading delays on slow networks.

---

## Feature 5: Visual Vikalp Recommender & PNR Status Integration

### 1. Problem Statement (Traceability: P5)
The Vikalp scheme (auto-assigning alternative trains for waitlisted tickets) is poorly understood by passengers. During booking, users select alternative trains from a cluttered popup table without route details. Post-booking, the PNR page fails to show if Vikalp is active, causing anxiety.

### 2. Proposed Solution (User Perspective)
When booking a waitlisted ticket, a simple Vikalp assistant appears showing options. It lists alternate trains with clear departure comparisons, travel times, and an estimated confirmation probability badge. In the PNR Status page, a Vikalp Tracking Panel is added showing the list of alternate trains currently being monitored, reassuring the passenger.

### 3. Before vs. After Wireframes

```
BEFORE: Checkboxes with no details, empty PNR Vikalp
┌────────────────────────────────────────┐
│ [ ] Opt Vikalp                         │
│ [ ] 12626    [ ] 22692    [ ] 12616    │
└────────────────────────────────────────┘

AFTER: Interactive Vikalp Selector (Booking Flow)
┌────────────────────────────────────────┐
│ OPT FOR ALTERNATIVE TRAINS (VIKALP)    │
├────────────────────────────────────────┤
│ Increase confirmation chances by 60%.   │
│ No extra charges if upgraded.          │
├────────────────────────────────────────┤
│ [x] 12626 Kerala Express (Leaves +2h)   │
│     Duration: 21h | Confirm Chance: 82% │
│                                        │
│ [x] 22692 Rajdhani Exp (Leaves +4h)    │
│     Duration: 19h | Confirm Chance: 91% │
├────────────────────────────────────────┤
│ [ Confirm Vikalp Selection (2 Trains) ]│
└────────────────────────────────────────┘

AFTER: PNR Status Page with Vikalp Tracking Panel (Mobile View)
┌────────────────────────────────────────┐
│ PNR: 4321987654 | Status: WL 12        │
├────────────────────────────────────────┤
│ 🛡️ VIKALP MONITORING: ACTIVE            │
│ We are monitoring alternate trains:    │
│ • 12626 Kerala Exp  - Seats available  │
│ • 22692 Rajdhani    - Waitlisted (WL3) │
│                                        │
│ Allocation occurs at chart prep.       │
└────────────────────────────────────────┘
```
**Interaction Annotations:**
* **Confirmation Chance Badge:** Visual indicator of probability (powered by historical reservation models).
* **PNR Monitoring Status:** Displays exact live status of the matched alternate trains.

### 4. Technical Implementation Plan
* **Affected Components:** Booking Flow UI, Vikalp Recommendation API, PNR Details Page, Database.
* **New Data Requirements:**
  - Table `pnr_details` in Database: Add column `vikalp_opted` (Boolean), `vikalp_train_numbers` (JSON Array).
* **API Changes:**
  - `GET /api/v1/vikalp/recommendations`
    - *Request:* `?from=NDLS&to=MAS&original_train=12622&date=2026-06-07`
    - *Response:* `[{ "train_no": "12626", "train_name": "Kerala Express", "dep_diff_hours": 2.0, "duration_hours": 21.0, "confirmation_chance": 82.5 }]`
  - `GET /api/v1/booking/pnr/status`
    - *Request:* `?pnr=4321987654`
    - *Response:* `{ "pnr": "4321987654", "status": "WL 12", "vikalp_active": true, "monitored_trains": [{ "train_no": "12626", "status": "AVAILABLE" }] }`
* **Frontend State:** `selectedVikalpTrains` array, `isVikalpModalOpen` (boolean).
* **Third-Party Services:** None. Runs on the core IRCTC database cluster.

### 5. Success Metrics
* Vikalp opt-in rate for waitlisted tickets increases from 25% to 65%.
* User search volume for alternative trains after booking drops by 30%.

### 6. Edge Cases & Constraints
* **Different Boarding Stations:** If an alternate train departs from a nearby station rather than the original station, the UI highlights this in red with a warning icon.

---

## Feature 6: Upfront cancellation refund breakdown details modal

### 1. Problem Statement (Traceability: P6)
When cancelling a ticket, users must click "Confirm Cancellation" blindly. IRCTC only displays the cancellation fee, convenience fee deductions, and final refund amount *after* the cancellation has been executed, leading to confusion and complaints.

### 2. Proposed Solution (User Perspective)
When a passenger selects a ticket to cancel and clicks "Cancel Ticket", a breakdown modal appears. This modal lists the original fare, the exact cancellation fee, convenience fees, and calculates the final refund amount. It also shows the refund method (e.g. UPI) and estimated credit time. The user only confirms the cancellation after seeing these numbers.

### 3. Before vs. After Wireframes

```
BEFORE: Blind cancellation alert dialog
┌────────────────────────────────────────┐
│ Are you sure you want to cancel this   │
│ ticket? Action cannot be undone.       │
│                                        │
│          [ YES ]       [ NO ]          │
└────────────────────────────────────────┘

AFTER: Upfront Cancellation Refund Breakdown Modal (Mobile View)
┌────────────────────────────────────────┐
│ CANCEL TICKET - REFUND PREVIEW         │
├────────────────────────────────────────┤
│ Review your refund breakdown before   │
│ confirming cancellation.               │
│                                        │
│   Original Ticket Fare:     ₹1,250.00  │
│   (-) Cancellation Fee:    -₹120.00    │
│   (-) Convenience Fee:      -₹35.00    │
│   ──────────────────────────────────   │
│   ESTIMATED REFUND:         ₹1,095.00  │
│                                        │
│ 💳 Refund Mode: Original Payment (UPI) │
│ 🕒 Expected Credit: 2-3 Business Days  │
├────────────────────────────────────────┤
│  ⚠️ Hitting confirm will permanently    │
│     cancel this ticket.                │
├────────────────────────────────────────┤
│     [ Keep Ticket ]   [ Confirm Cancel ]│
└────────────────────────────────────────┘
```
**Interaction Annotations:**
* **Itemized Calculation:** Shows exact subtraction lines so users understand why fees are deducted.
* **Refund Method & Timeline:** Clear estimation of where and when the money will arrive.
* **Secondary Actions:** High-contrast difference between keeping the ticket and cancelling.

### 4. Technical Implementation Plan
* **Affected Components:** Booking History Page, Refund Calculation Engine, Cancellation API.
* **New Data Requirements:** None. Calculations are derived on the fly from the database fare tables.
* **API Changes:**
  - `POST /api/v1/cancellation/preview`
    - *What it does:* Previews refund calculations before executing.
    - *Request:* `{ "pnr": "4321987654", "passenger_ids": [1, 2] }`
    - *Response:* `{ "original_fare": 1250.00, "cancellation_fee": 120.00, "convenience_fee": 35.00, "final_refund": 1095.00, "refund_destination": "UPI", "refund_eta_days": 3 }`
  - `POST /api/v1/cancellation/confirm`
    - *What it does:* Commits the cancellation.
    - *Request:* `{ "pnr": "4321987654", "passenger_ids": [1, 2], "expected_refund": 1095.00 }`
    - *Response:* `{ "status": "cancelled", "refund_reference": "REF_998877" }`
* **Frontend State:** `refundPreview` (object containing breakdown), `isCalculating` (boolean).
* **Third-Party Services:** Integration with CRIS refund gateways.

### 5. Success Metrics
* Cancellation refund dispute queries to customer service drop by 45%.
* Accidental cancellation rates decrease by 20%.

### 6. Edge Cases & Constraints
* **Chart Preparation Proximity:** If cancellation is requested within 4 hours of departure, the UI contacts the server to check if the chart has been prepared. If prepared, the cancellation is blocked and the user is redirected to the TDR (Ticket Deposit Receipt) filing page.

---

## Peer Review Feedback & Technical Hardening

A peer review simulation was conducted with a **Senior Product Manager** and a **Principal Systems Architect** on the top features. The specifications have been hardened with the following updates:

### Hardening 1: Tatkal Queue Failover & Circuit Breaking (PM & Architecture Feedback)
* *Challenge:* "What if the Redis Cluster crashes or the Queue Worker fails under peak Tatkal load?"
* *Revision:* Added a circuit breaker pattern to the Gateway. If Redis latency exceeds 200ms or crashes, the system automatically bypasses the active queue and falls back to a **local in-memory node queue (Rate-Limited Mode)**. A message is sent to the frontend displaying: *"System is experiencing heavy load. Bookings are rate-limited. Retry in 30 seconds."*

### Hardening 2: URL Filter Sanitization & SQL Injection Defense (Security Feedback)
* *Challenge:* "If search filters are persisted in the URL query string, users might attempt SQL injection attacks by modifying parameters in the address bar."
* *Revision:* Hardened Feature 2's backend. The `/api/v1/trains` search API is modified to pass all parsed URL parameters through an explicit JSON Schema Validator middleware before executing database queries. Any query parameter that does not conform to strict type assertions (e.g. array of pre-approved class codes like `SL,3A`) is immediately discarded and logged.

### Hardening 3: Refund Calculation Validation (PM & Audit Feedback)
* *Challenge:* "What happens if a user opens the cancellation preview modal, keeps the modal open for 2 hours (during which the departure time approaches and cancellation fees increase), and then clicks confirm? They will receive less refund than the preview showed."
* *Revision:* Modified the cancellation API (`/api/v1/cancellation/confirm`) to accept the `expected_refund` from the preview call. The backend recalculates the refund at the exact moment of confirmation. If the actual refund is lower than the user's previewed amount (due to crossing a timeline threshold), the cancellation is blocked, and the modal refreshes with the updated refund breakdown and a notice: *"Refund fees updated due to proximity to departure."*
