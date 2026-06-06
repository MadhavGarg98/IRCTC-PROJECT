# Impact vs. Effort Prioritization Matrix

This document scores and prioritizes the 6 proposed IRCTC feature solutions using a 2x2 Impact vs. Effort matrix.

---

## 1. Prioritization Rubric

### Impact Scoring (1 to 5)
* **5 (Critical):** Affects the core booking flow, prevents site crashes, or impacts >80% of peak-hour users.
* **4 (High):** Resolves major transactional blockers, prevents significant user drop-offs, or affects >50% of users.
* **3 (Medium):** Solves severe user frustrations or specialized flow failures (e.g., elderly preferences, cancellations).
* **2 (Low):** Fixes minor visual bugs or peripheral features with small target audiences.
* **1 (Negligible):** Purely cosmetic changes with no functional impact on metrics.

### Effort Scoring (1 to 5)
* **5 (Very High):** Requires new infrastructure (e.g., streaming queues, ML pipelines), changes to third-party CRIS APIs, or major database schema migrations.
* **4 (High):** Touches multiple layers (Frontend + Backend + DB), requires complex state handling, or poses high deployment risk.
* **3 (Medium):** Touches Frontend and Backend API, but requires no new infrastructure or database updates.
* **2 (Low):** Frontend-only change or simple backend API addition with no structural risk.
* **1 (Very Low):** Basic styling or text changes requiring less than a day of development.

---

## 2. Pre-Placement Scoring Table

| Feature ID | Feature Name | Impact Score | Effort Score | Priority Quadrant | Key Drivers |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **F1** | Tatkal Booking Virtual Queue | 5 | 5 | **Major Projects** | Solves peak crashes (100k+ users) but requires Redis-backed queueing infrastructure. |
| **F2** | Persistent URL Search Filters | 4 | 2 | **Quick Wins** | Improves search usability for all users; client-only router sync with zero backend risk. |
| **F3** | Seat Preference Caching & Validation | 3 | 2 | **Quick Wins** | Eliminates frustrating re-entry for families/elderly; frontend cache + payload validation. |
| **F4** | CAPTCHA Modernization & sliding TTL | 4 | 3 | **Quick Wins** | Eliminates infinite login loops; replaces CAPTCHA engine with Redis TTL and slider UI. |
| **F5** | AI Waitlist Predictor & Vikalp Panel | 4 | 4 | **Major Projects** | Reduces waitlist anxiety and churn; requires ML model pipelines and PNR DB schema changes. |
| **F6** | Cancellation Refund Breakdown Modal | 4 | 2 | **Quick Wins** | Provides financial transparency before cancel; runs on-the-fly calculations via simple API. |

---

## 3. The 2x2 Prioritization Matrix

```
        HIGH
          ▲
          │
          │     🚀 QUICK WINS                     🏗️ MAJOR PROJECTS
          │
          │  * F2: URL Search Filters          * F1: Tatkal Virtual Queue
          │  * F3: Seat Preference Caching     * F5: AI Waitlist Predictor &
          │  * F4: CAPTCHA Modernization             Vikalp Panel
   I      │  * F6: Refund Breakdown Modal
   M      │
   P      │──────────────────────────────────────────────────────────────
   A      │
   C      │     🧩 FILL-INS                       ❌ TIME SINKS
   T      │
          │  (None identified)                 (None identified)
          │
          │
          │
          └──────────────────────────────────────────────────────────────►
        LOW                            EFFORT                          HIGH
```

---

## 4. Placement Justifications (3 Sentences Each)

### F1: Tatkal Booking Virtual Queue (Major Projects)
This feature addresses site-wide crashes affecting hundreds of thousands of users daily, which represents a critical impact on IRCTC's core booking flow. However, implementation is highly complex, requiring a Redis-backed queue system, token validation, and rate-limiting infrastructure at the API gateway level. Therefore, it is classified as a Major Project that requires extensive architectural planning and load testing.

### F2: Persistent URL Search Filters (Quick Wins)
This change directly improves the user search experience for millions of travelers by fixing visual state discrepancies and broken browser back-button interactions. Since the state synchronization is handled entirely on the client side using the HTML5 History API, it requires zero backend or database modifications. Because it offers high user value with minimal engineering risk, it is placed in the Quick Wins quadrant.

### F3: Seat Preference Caching & Validation (Quick Wins)
Ensuring that elderly and family passengers do not lose their seat preferences or have their forms cleared during checkout is a high-value UX improvement. The effort required is low, as it relies on simple local storage caching (IndexedDB) on the client side combined with schema validation on the existing booking payload. It is classified as a Quick Win due to its high impact on vulnerable travelers and simple frontend-focused implementation.

### F4: CAPTCHA Modernization & sliding TTL (Quick Wins)
Replacing broken text-captchas with a slider interface drastically reduces checkout abandonment and login failure rates for all users. The development effort is moderate, requiring a backend canvas-drawing service and Redis token validation but no changes to core database schemas. Thus, it serves as a Quick Win by providing immediate relief to checkout bottleneck frustrations with low deployment risk.

### F5: AI Waitlist Predictor & Vikalp Panel (Major Projects)
This solution significantly reduces waitlist anxiety and booking churn by providing probability predictions and tracking alternate trains for millions of waitlisted users. The engineering effort is high because it requires deploying an ML pipeline, importing historical booking data from CRIS, and adjusting database schemas to support Vikalp tracking. Because of the combination of high user impact and complex machine learning infrastructure, it is placed in the Major Projects quadrant.

### F6: Cancellation Refund Breakdown Modal (Quick Wins)
Providing transparent financial breakdowns before permanent cancellation directly impacts customer satisfaction and reduces refund-related support tickets. The implementation effort is low because the calculations run dynamically on the backend using existing fare rules, requiring only a new preview endpoint and a frontend modal. Therefore, it is classified as a Quick Win since it fixes a major transaction transparency issue with minimal development overhead.
